# Biblioteca Municipal de Villanorte

Aplicación de ejemplo para **Servicios de Red e Internet** (2.º ASIR). Publica dos servicios internos en Kubernetes —la web de la biblioteca y un catálogo simulado— con una base Kustomize reutilizable, dos variantes (desarrollo y producción) y un `Makefile` que concentra todo el ciclo de vida.

## Introducción

La biblioteca municipal de Villanorte necesita publicar dos servicios internos —su página web y un servicio de consulta del catálogo— y poder desplegarlos en desarrollo y en producción sin duplicar ficheros. Esta práctica resuelve esa necesidad con Kustomize y un `Makefile`.

La solución se compone de tres piezas:

- **La base (`base/`)** contiene los cuatro manifiestos comunes a todos los entornos: el Deployment y el Service `web` (nginx con versión fija, 2 réplicas, requests, limits y puerto con nombre `http`) y el Deployment y el Service `catalogo` (`hashicorp/http-echo`, que responde con el texto del catálogo en el puerto 5678). Todos los objetos llevan la etiqueta común `part-of: biblioteca` y la base **no** incluye ningún namespace, porque el namespace es una decisión de cada entorno.
- **Las variantes (`overlays/`)** reutilizan la base sin modificarla. Desarrollo crea el namespace `biblioteca-dev`, fija 1 réplica por servicio y cambia el texto del catálogo a `[DESARROLLO]` con un parche. Producción crea `biblioteca-prod`, fija 3 réplicas de web y 2 de catálogo, cambia el texto a `[PRODUCCION]` con un parche y duplica el límite de memoria de web (de 128Mi a 256Mi) con otro. Las réplicas se ajustan con el transformador `replicas`; el texto y la memoria, con parches estratégicos.
- **El `Makefile`** concentra el ciclo de vida en ocho objetivos —`help`, `ver`, `validar`, `deploy`, `test`, `estado`, `borrar` y `todo`— con la variable `ENTORNO ?= desarrollo`, para desplegar un entorno u otro sin cambiar de carpeta ni de comandos.

El resto del documento describe cómo se usa el Makefile, presenta los manifiestos y las variantes, y documenta las **siete comprobaciones** del enunciado con sus salidas reales y capturas de terminal, además de las respuestas a las tres preguntas finales. El alcance es el de un servicio interno (`ClusterIP`, sin Ingress ni persistencia): el objetivo es la reutilización de manifiestos y la automatización, no la aplicación completa de la biblioteca.

![Diagrama de arquitectura: Services hacia Deployments](docs/diagramas/arquitectura-biblioteca.png)

## Contenido

```text
biblioteca/
├── Makefile
├── README.md
├── base/
│   ├── kustomization.yaml
│   ├── web-deployment.yaml
│   ├── web-service.yaml
│   ├── catalogo-deployment.yaml
│   └── catalogo-service.yaml
├── overlays/
│   ├── desarrollo/
│   │   ├── kustomization.yaml
│   │   ├── namespace.yaml
│   │   └── patch-catalogo-texto.yaml
│   └── produccion/
│       ├── kustomization.yaml
│       ├── namespace.yaml
│       ├── patch-catalogo-texto.yaml
│       └── patch-web-memoria.yaml
└── docs/
    ├── capturas/          # evidencias reales de las comprobaciones
    └── diagramas/         # arquitectura y estructura Kustomize (SVG/PNG)
```

## Requisitos

- Un clúster de Kubernetes accesible con `kubectl` (probado en **k3d/k3s**, Kubernetes 1.35).
- `kubectl` con Kustomize integrado (probado con kubectl 1.34.1 y Kustomize 5.7.1).
- **GNU Make** y Zsh (las recetas del Makefile se ejecutan con `/bin/bash`; probado en WSL2 Ubuntu con GNU Make 4.4.1).

No se necesita instalar `kustomize` por separado: se usa `kubectl kustomize`.

## Uso rápido

```zsh
make help                        # ayuda (objetivo por defecto)
make validar                     # genera las dos variantes sin aplicar nada
make todo                        # desarrollo: validar + deploy + test
make todo ENTORNO=produccion     # producción
make estado                      # Deployments y Services de la aplicación
make borrar                      # borra la variante de desarrollo
make borrar ENTORNO=produccion   # borra la variante de producción
```

`ENTORNO` vale `desarrollo` (por defecto) o `produccion`. Cualquier otro valor detiene la ejecución antes de tocar el clúster:

```zsh
make deploy ENTORNO=staging
Makefile:13: *** ENTORNO no válido: 'staging'. Usa ENTORNO=desarrollo o ENTORNO=produccion.  Alto.
```

### Objetivos del Makefile

| Objetivo | Qué hace |
| --- | --- |
| `help` | Muestra la ayuda. Es el objetivo por defecto (`.DEFAULT_GOAL`). |
| `ver` | Imprime el YAML final de la variante con `kubectl kustomize`, sin aplicarlo. |
| `validar` | Genera **las dos** variantes y falla si falta un recurso o el YAML no se construye. |
| `deploy` | Valida, aplica la variante con `kubectl apply -k` y espera con `rollout status` a que web y catálogo terminen su despliegue. |
| `test` | Crea un Pod temporal con `curlimages/curl`, consulta `http://web/` y `http://catalogo/` por el nombre del Service, muestra el texto del catálogo y borra el Pod. Si algo no responde, el objetivo falla. |
| `estado` | Lista los Deployments y Services con `part-of=biblioteca` en todos los namespaces. |
| `borrar` | Elimina los objetos de la variante con `kubectl delete -k` (incluido su namespace). |
| `todo` | Ejecuta `validar`, `deploy` y `test`, en ese orden. |

Todos los objetivos están declarados en `.PHONY`.

## Manifiestos base

La base es común a los dos entornos y **no contiene ningún namespace**. Cada objeto lleva la etiqueta `part-of: biblioteca`; el transformador `labels` de Kustomize la añade también a los selectores (`includeSelectors: true`), de modo que Services y Deployments siguen apuntando a los mismos Pods.

| Objeto | Imagen / tipo | Puertos | Recursos |
| --- | --- | --- | --- |
| `Deployment/web` | `nginx:1.28.0-alpine`, 2 réplicas | contenedor `http` → 80/TCP | requests 50m CPU / 64Mi; limits 200m / 128Mi |
| `Service/web` | `ClusterIP` | 80 → `targetPort: http` | — |
| `Deployment/catalogo` | `hashicorp/http-echo:1.0.0`, 2 réplicas | contenedor `http` → 5678/TCP | requests 25m CPU / 32Mi; limits 100m / 64Mi |
| `Service/catalogo` | `ClusterIP` | 80 → `targetPort: 5678` | — |

El catálogo responde con `-text=Catálogo de la Biblioteca de Villanorte` y escucha en `:5678`. La web incluye probes de readiness y liveness sobre el puerto con nombre `http`.

## Variantes

| | `overlays/desarrollo` | `overlays/produccion` |
| --- | --- | --- |
| Namespace (lo crea el overlay) | `biblioteca-dev` | `biblioteca-prod` |
| Etiqueta común | `entorno: desarrollo` | `entorno: produccion` |
| Réplicas web / catálogo | 1 / 1 | 3 / 2 |
| Texto del catálogo | parche con `[DESARROLLO]` | parche con `[PRODUCCION]` |
| Límite de memoria de web | el de la base (`128Mi`) | parche a `256Mi` (el doble) |

Las réplicas se cambian con el transformador `replicas` (no con un parche); el texto y la memoria se cambian con parches estratégicos. **La base no se modifica para ningún entorno.**

![Estructura Kustomize: base, overlays y namespaces](docs/diagramas/estructura-kustomize.png)

## Comprobaciones

Las siete comprobaciones del enunciado se ejecutaron sobre un clúster k3d real. Las capturas están en `docs/capturas/` y se enlazan en cada apartado.

### 1. `make todo` en los dos entornos

La primera ejecución, sobre un clúster sin los namespaces, creó `biblioteca-dev` y `biblioteca-prod`. Las capturas corresponden a una ejecución completa posterior sobre el mismo clúster, por eso los objetos aparecen como `unchanged`; lo importante es que las dos variantes siguen conviviendo y que el test final pasa.

```zsh
make todo
==> Generando overlays/desarrollo
==> Generando overlays/produccion
OK: las dos variantes se generan sin errores
==> Aplicando desarrollo en el namespace biblioteca-dev
namespace/biblioteca-dev unchanged
service/catalogo unchanged
service/web unchanged
deployment.apps/catalogo unchanged
deployment.apps/web unchanged
==> Esperando a que web y catalogo estén listos
deployment "web" successfully rolled out
deployment "catalogo" successfully rolled out
OK: desarrollo desplegado en biblioteca-dev
...
OK: web y catalogo responden en desarrollo
```

```zsh
make todo ENTORNO=produccion
==> Aplicando produccion en el namespace biblioteca-prod
namespace/biblioteca-prod unchanged
service/catalogo unchanged
service/web unchanged
deployment.apps/catalogo unchanged
deployment.apps/web unchanged
==> Esperando a que web y catalogo estén listos
deployment "web" successfully rolled out
deployment "catalogo" successfully rolled out
OK: produccion desplegado en biblioteca-prod
...
OK: web y catalogo responden en produccion
```

![make todo en desarrollo, desde un clúster limpio](docs/capturas/terminal-todo-desarrollo.png)

![make todo en producción](docs/capturas/terminal-todo-produccion.png)

### 2. `make test` muestra el texto correcto en cada entorno

El Pod temporal consulta los Services por su nombre DNS (`web` y `catalogo`) dentro del namespace de la variante. El texto cambia según el parche del overlay.

```zsh
make test
==> Probando los Services de desarrollo desde un Pod temporal
--- web ---
HTTP 200
<title>Welcome to nginx!</title>
--- catalogo ---
[DESARROLLO] Catálogo de la Biblioteca de Villanorte

OK: web y catalogo responden en desarrollo
```

```zsh
make test ENTORNO=produccion
==> Probando los Services de produccion desde un Pod temporal
--- web ---
HTTP 200
<title>Welcome to nginx!</title>
--- catalogo ---
[PRODUCCION] Catálogo de la Biblioteca de Villanorte

OK: web y catalogo responden en produccion
```

![make test en desarrollo](docs/capturas/terminal-test-desarrollo.png)

![make test en producción](docs/capturas/terminal-test-produccion.png)

### 3. `make estado` muestra las réplicas correctas

```zsh
make estado
==> Deployments y Services con la etiqueta part-of=biblioteca
NAMESPACE         NAME                       READY   UP-TO-DATE   AVAILABLE   AGE
biblioteca-dev    deployment.apps/catalogo   1/1     1            1           2m
biblioteca-dev    deployment.apps/web        1/1     1            1           2m
biblioteca-prod   deployment.apps/catalogo   2/2     2            2           1m
biblioteca-prod   deployment.apps/web        3/3     3            3           1m

NAMESPACE         NAME               TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)   AGE
biblioteca-dev    service/catalogo   ClusterIP   10.43.57.23    <none>        80/TCP    2m
biblioteca-dev    service/web        ClusterIP   10.43.11.13    <none>        80/TCP    2m
biblioteca-prod   service/catalogo   ClusterIP   10.43.94.217   <none>        80/TCP    115s
biblioteca-prod   service/web        ClusterIP   10.43.203.22   <none>        80/TCP    115s
```

Desarrollo queda en **1/1** para web y catálogo; producción en **3/3** y **2/2**. Los nombres y las IPs son los del clúster de laboratorio.

![make estado con las dos variantes desplegadas](docs/capturas/terminal-estado.png)

### 4. `make ver ENTORNO=produccion` duplica el límite de memoria de web

La base fija `128Mi`; el parche de producción lo sube a `256Mi`. El resto del bloque `resources` se conserva.

```zsh
grep -n -B2 -A1 'memory: 128Mi' base/web-deployment.yaml
28-            limits:
29-              cpu: 200m
30:              memory: 128Mi
31-            readinessProbe:

make ver ENTORNO=produccion | grep -n -B2 -A1 'memory: 256Mi'
134-          limits:
135-            cpu: 200m
136:            memory: 256Mi
137-          requests:
```

El `cpu` sigue en `200m` y el request en `64Mi`: el parche solo toca `limits.memory`.

![Límite de memoria de la base y de producción](docs/capturas/terminal-ver-produccion-memoria.png)

### 5. Un cambio en la versión de nginx llega a los dos entornos

La imagen se declara una sola vez, en `base/web-deployment.yaml`. Se cambió de `nginx:1.27.5-alpine` a `nginx:1.28.0-alpine` y se volvieron a aplicar las dos variantes; los Pods de ambos namespaces quedaron con la nueva imagen.

```zsh
grep -n 'image: nginx' base/web-deployment.yaml
19:          image: nginx:1.28.0-alpine

make ver ENTORNO=desarrollo | grep 'image: nginx'
      - image: nginx:1.28.0-alpine
make ver ENTORNO=produccion | grep 'image: nginx'
      - image: nginx:1.28.0-alpine

kubectl get pods -n biblioteca-dev  -l app.kubernetes.io/name=web -o 'custom-columns=NAME:.metadata.name,IMAGE:.status.containerStatuses[0].image'
NAME                    IMAGE
web-655d9c966b-h54j4    docker.io/library/nginx:1.28.0-alpine

kubectl get pods -n biblioteca-prod -l app.kubernetes.io/name=web -o 'custom-columns=NAME:.metadata.name,IMAGE:.status.containerStatuses[0].image'
NAME                    IMAGE
web-86bfff47bc-j7pc9    docker.io/library/nginx:1.28.0-alpine
web-86bfff47bc-pwtzx    docker.io/library/nginx:1.28.0-alpine
web-86bfff47bc-wcqzx    docker.io/library/nginx:1.28.0-alpine
```

No se tocó ningún overlay ni se duplicó el manifiesto: ambos heredan la imagen de la base.

![Cambio de versión de nginx propagado a los dos entornos](docs/capturas/terminal-cambio-version.png)

![Pods de web ejecutando nginx:1.28.0-alpine en desarrollo y producción](docs/capturas/terminal-cambio-version-pods.png)

### 6. `make validar` falla antes de desplegar si un recurso no existe

Se renombró `web-service.yaml` en una copia de trabajo para simular un error de escritura. `make validar` devolvió un código distinto de cero y no llegó a aplicar nada; al restaurar el fichero, volvió a pasar.

```zsh
make validar; echo "codigo de salida: $?"
==> Generando overlays/desarrollo
error: accumulating resources: ... '/home/nieves/lab-biblioteca/base/web-service.yaml': no such file or directory ...
make: *** [Makefile:52: validar] Error 1
codigo de salida: 2

mv base/web-service.yaml.bak base/web-service.yaml
make validar
==> Generando overlays/desarrollo
==> Generando overlays/produccion
OK: las dos variantes se generan sin errores
```

La prueba se hizo en `~/lab-biblioteca`, una copia del laboratorio, para no dejar el árbol de entrega a medias.

![make validar detecta un recurso inexistente](docs/capturas/terminal-validar-error.png)

### 7. `make borrar` deja el clúster sin rastro

```zsh
make borrar
==> Borrando desarrollo del namespace biblioteca-dev
namespace "biblioteca-dev" deleted
service "catalogo" deleted from biblioteca-dev namespace
service "web" deleted from biblioteca-dev namespace
deployment.apps "catalogo" deleted from biblioteca-dev namespace
deployment.apps "web" deleted from biblioteca-dev namespace
OK: desarrollo eliminado

make borrar ENTORNO=produccion
==> Borrando produccion del namespace biblioteca-prod
namespace "biblioteca-prod" deleted
...
OK: produccion eliminado

kubectl get ns | grep biblioteca || echo 'sin namespaces biblioteca-*'
sin namespaces biblioteca-*

kubectl get deployments,services -A -l part-of=biblioteca
No resources found
```

![make borrar en los dos entornos y comprobación final](docs/capturas/terminal-borrar.png)

Para que la captura salga completa, los comandos de este apartado se agruparon en un script auxiliar; la salida es la misma que produce la secuencia mostrada arriba.

### Resumen de evidencias

| # | Comprobación | Resultado | Captura |
| --- | --- | --- | --- |
| 1 | `make todo` en desarrollo y producción | ambos namespaces creados y listos a la vez | `terminal-todo-desarrollo.png`, `terminal-todo-produccion.png` |
| 2 | `make test` en cada entorno | `[DESARROLLO]` y `[PRODUCCION]` | `terminal-test-desarrollo.png`, `terminal-test-produccion.png` |
| 3 | `make estado` | 1/1 y 3/2 réplicas | `terminal-estado.png` |
| 4 | `make ver ENTORNO=produccion` | `128Mi` → `256Mi` | `terminal-ver-produccion-memoria.png` |
| 5 | Cambio de versión en la base | `1.28.0-alpine` en ambos entornos y en los Pods | `terminal-cambio-version.png`, `terminal-cambio-version-pods.png` |
| 6 | Recurso inexistente en `resources` | `make validar` falla con código 2 | `terminal-validar-error.png` |
| 7 | `make borrar` en ambos entornos | sin namespaces ni recursos | `terminal-borrar.png` |

## Preguntas del enunciado

### 1. ¿Por qué el namespace se crea en cada variante y no en la base?

Porque el namespace es la frontera del entorno, no una propiedad de la aplicación. La base debe poder reutilizarse tal cual en desarrollo, producción o un futuro entorno de pruebas; si llevara `namespace: biblioteca-dev`, todas las variantes heredarían ese namespace y no podrían convivir. Al crear el objeto `Namespace` en cada overlay, cada variante es autónoma: `biblioteca-dev` y `biblioteca-prod` pueden existir a la vez, tienen sus propias políticas y se pueden borrar por separado sin arrastrar a la otra. En mi código, `base/kustomization.yaml` no tiene la clave `namespace` y cada `overlays/*/kustomization.yaml` fija la suya y añade su `namespace.yaml`.

### 2. ¿Qué diferencia hay entre cambiar las réplicas con `replicas` y hacerlo con un parche?

`replicas` es un transformador específico de Kustomize: se le indica el nombre del Deployment y el número, y solo modifica `spec.replicas`. Es declarativo, corto y difícil de romper. Un parche estratégico puede cambiar cualquier campo, pero hay que escribir la ruta completa (`spec.template...`) y se corre el riesgo de tocar más de lo necesario o de que el merge no sea el esperado. En la práctica usé `replicas` para 1/1 y 3/2, y reservé los parches para lo que no tiene transformador propio: los `args` del catálogo y `resources.limits.memory` de web. Si mañana quiero 5 réplicas, cambio una línea del overlay; si uso un parche, tengo que replicar la estructura del Deployment.

### 3. Si mañana hubiera un entorno de pruebas, ¿qué ficheros crearías y cuáles no tocarías?

Crearía una carpeta `overlays/pruebas/` con su `kustomization.yaml`, su `namespace.yaml` (por ejemplo, `biblioteca-test`) y los parches propios de ese entorno (texto `[PRUEBAS]`, réplicas y memoria que correspondan). No tocaría `base/` ni `overlays/desarrollo/` ni `overlays/produccion/`: seguirían siendo válidos y podrían desplegarse a la vez. En el `Makefile` sí habría que añadir `pruebas` a `ENTORNOS_VALIDOS` y a la traducción de `ENTORNO` a namespace; es la única pieza que hoy tiene una lista cerrada. Si previera muchos entornos, sustituiría ese `ifeq` por una convención (`biblioteca-$(ENTORNO)`) para no editar el Makefile cada vez.

## Notas de implementación

- **Puerto con nombre:** el contenedor de web expone `name: http` y el Service usa `targetPort: http`. Así el Service no depende del número si algún día cambia el puerto del contenedor. En catálogo se usa `targetPort: 5678` porque el enunciado pide explícitamente ese destino.
- **Etiquetas y selectores:** `labels` con `includeSelectors: true` añade `part-of` y `entorno` tanto a las etiquetas como a los selectores. Los Services y los Deployments seleccionan exactamente los mismos Pods.
- **Espera real:** `deploy` usa `kubectl rollout status`, no `kubectl wait --for=condition=available`. La condición `available` puede cumplirse con Pods antiguos todavía en ejecución durante un rolling update; `rollout status` espera a que la actualización termine.
- **Prueba autocontenida:** `test` crea un Pod `curlimages/curl`, espera a que esté listo, ejecuta `curl` contra los Services y lo borra. Si `curl` falla, el código de salida del `exec` hace fallar el objetivo.
- **Limpieza:** `borrar` elimina también el objeto `Namespace`, por eso no quedan Deployments, Services ni Pods huérfanos.

## Git y entrega

El repositorio incluye una etiqueta `lab-biblioteca` sobre la versión final. Los commits se organizan por partes:

| Commit | Contenido |
| --- | --- |
| `chore` | Estructura inicial y `.gitignore` |
| `base` | Manifiestos comunes de web y catálogo con `part-of` |
| `overlays` | Variantes de desarrollo y producción con namespace, réplicas y parches |
| `make` | Objetivos `help`, `ver`, `validar`, `deploy`, `test`, `estado`, `borrar` y `todo` |
| `docs` | Diagramas y capturas de las comprobaciones |
| `readme` | Uso, comprobaciones y respuestas |
| `informe` | Memoria técnica del laboratorio |
| `style` | Capturas con zsh, bloques Dracula y esquinas rectas |

## Referencias

1. Kubernetes. *Deployments*. https://kubernetes.io/docs/concepts/workloads/controllers/deployment/ (consultado el 10/12/2026).
2. Kubernetes. *Services*. https://kubernetes.io/docs/concepts/services-networking/service/ (consultado el 10/12/2026).
3. Kubernetes. *kubectl kustomize*. https://kubernetes.io/docs/tasks/manage-kubernetes-objects/kustomization/ (consultado el 10/12/2026).
4. Kustomize. *labels, replicas y patches*. https://kubectl.docs.kubernetes.io/references/kustomize/kustomization/ (consultado el 10/12/2026).
5. GNU Make. *GNU Make Manual*. https://www.gnu.org/software/make/manual/ (consultado el 10/12/2026).
