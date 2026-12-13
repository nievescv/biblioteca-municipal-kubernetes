---
title: "Biblioteca municipal en Kubernetes"
subtitle: "Kustomize con base y variantes, y un Makefile para gestionarlo todo"
author: "Nieves Casado Vicente"
subject: "Servicios de Red e Internet"
course: "2º ASIR"
---

# 1. Introducción y objetivos

La biblioteca municipal de Villanorte necesita publicar dos servicios internos en Kubernetes: la web de la biblioteca, servida con nginx, y un catálogo simulado con `hashicorp/http-echo`. La aplicación debe funcionar en dos entornos —desarrollo y producción— sin duplicar manifiestos, y toda la operación debe poder ejecutarse desde un `Makefile`. Este informe documenta el diseño, la implementación y las siete comprobaciones solicitadas, con las salidas reales obtenidas en un clúster k3d.

## 1.1. Contexto y alcance

El ejercicio pide una base Kustomize común, dos overlays que fijen namespace, réplicas, textos y límites, y ocho objetivos de Make. La entrega se organiza en `k8s/labs/biblioteca/` y se etiqueta con `lab-biblioteca`. El alcance es deliberadamente acotado: servicios `ClusterIP`, sin Ingress ni persistencia, porque el objetivo es demostrar la reutilización de manifiestos y la automatización del ciclo de vida, no construir una aplicación completa.

## 1.2. Objetivos

- Publicar `web` y `catalogo` con versiones de imagen fijas, puertos con nombre, requests, limits y probes.
- Mantener una única base sin namespace y dos variantes que no la modifiquen.
- Cambiar el texto del catálogo y el límite de memoria de web con parches.
- Concentrar validación, despliegue, prueba, estado y borrado en un `Makefile` con `ENTORNO` configurable.
- Documentar las siete comprobaciones con evidencias reales y responder a las preguntas del enunciado.

## 1.3. Entorno de laboratorio

El trabajo se ejecutó en Windows 11 con WSL2 (Ubuntu), un clúster k3d de un servidor y un agente, `kubectl` 1.34.1 con Kustomize 5.7.1 y GNU Make 4.4.1. Las capturas se tomaron en Windows Terminal con el perfil de Ubuntu y el prompt real de zsh; no se manipuló la salida.

| Elemento | Versión / detalle |
| --- | --- |
| Sistema anfitrión | Windows 11, WSL2 Ubuntu |
| Clúster | k3d, Kubernetes 1.35.5+k3s1 |
| kubectl | v1.34.1 (Kustomize v5.7.1) |
| GNU Make | 4.4.1 |
| Namespaces de la práctica | `biblioteca-dev`, `biblioteca-prod` |

# 2. Diseño de la solución

## 2.1. Arquitectura de la aplicación

Cada entorno contiene dos Services `ClusterIP` y dos Deployments. El Service `web` publica el puerto 80 y lo dirige al puerto con nombre `http` del contenedor nginx (80). El Service `catalogo` publica el puerto 80 y lo dirige al 5678 de `http-echo`. Los Deployments seleccionan sus Pods por `app.kubernetes.io/name`; la etiqueta común `part-of: biblioteca` permite listar todos los objetos de la aplicación y el overlay añade `entorno`.

![Arquitectura: Services hacia Deployments](figures/arquitectura-biblioteca.png)

La misma topología se repite en `biblioteca-dev` y `biblioteca-prod`; lo que cambia es el namespace, el número de réplicas, el texto del catálogo y el límite de memoria de web.

<div style="break-before: page;"></div>

## 2.2. Organización Kustomize

La base contiene los cuatro manifiestos y un `kustomization.yaml` que los agrupa y añade `part-of: biblioteca` con `includeSelectors: true`. Los overlays no copian ficheros: referencian `../../base`, crean su propio `Namespace`, fijan réplicas con el transformador `replicas` y aplican parches estratégicos para el texto y la memoria.

![Estructura Kustomize: base, overlays y namespaces](figures/estructura-kustomize.png)

Esta separación es la que permite desplegar las dos variantes a la vez sin que compartan namespace ni se pisen los selectores.

## 2.3. Decisiones de diseño

- **Sin namespace en la base.** El namespace es una decisión del entorno; si estuviera en la base, ambas variantes caerían en el mismo y no podrían convivir.
- **Versiones fijas.** `nginx:1.28.0-alpine` y `hashicorp/http-echo:1.0.0`; no se usan etiquetas móviles como `latest`.
- **Puerto con nombre.** El contenedor de web declara `name: http` y el Service usa `targetPort: http`, de modo que el Service no dependa del número.
- **Requests y limits.** web: 50m/64Mi de request y 200m/128Mi de limit; catálogo: 25m/32Mi y 100m/64Mi. Producción duplica solo el límite de memoria de web.
- **Probes.** web incorpora readiness y liveness sobre `/` y el puerto `http`; son ligeras y permiten que `rollout status` refleje disponibilidad real.
- **Etiquetas con selectores.** `labels` con `includeSelectors: true` añade `part-of` y `entorno` a las etiquetas y a los selectores; Services y Deployments siguen apuntando a los mismos Pods.

# 3. Manifiestos base

## 3.1. Deployment web

El Deployment declara dos réplicas, la imagen fija de nginx, el puerto con nombre y el bloque de recursos. El fragmento esencial es este:

```yaml
spec:
  replicas: 2
  selector:
    matchLabels:
      app.kubernetes.io/name: web
  template:
    metadata:
      labels:
        app.kubernetes.io/name: web
    spec:
      containers:
        - name: web
          image: nginx:1.28.0-alpine
          ports:
            - name: http
              containerPort: 80
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 200m
              memory: 128Mi
```

## 3.2. Services

`web` es `ClusterIP` en el puerto 80 y apunta al puerto con nombre `http`. `catalogo` también es `ClusterIP` en el 80, pero su `targetPort` es 5678, el puerto en el que escucha `http-echo`.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: catalogo
spec:
  type: ClusterIP
  selector:
    app.kubernetes.io/name: catalogo
  ports:
    - name: http
      port: 80
      targetPort: 5678
```

## 3.3. Deployment catálogo

El catálogo usa `hashicorp/http-echo:1.0.0`, dos réplicas y los argumentos que fijan el texto y el puerto. El texto de la base es el genérico; cada overlay lo sustituye con un parche.

```yaml
args:
  - "-text=Catálogo de la Biblioteca de Villanorte"
  - "-listen=:5678"
```

## 3.4. kustomization de la base

La base agrupa los cuatro manifiestos y añade la etiqueta común. No contiene la clave `namespace`.

```yaml
resources:
  - web-deployment.yaml
  - web-service.yaml
  - catalogo-deployment.yaml
  - catalogo-service.yaml

labels:
  - pairs:
      part-of: biblioteca
    includeSelectors: true
```

# 4. Variantes y parches

## 4.1. Overlay de desarrollo

`overlays/desarrollo/` crea el namespace `biblioteca-dev`, añade `entorno: desarrollo`, fija una réplica de cada Deployment, aplica el parche del texto `[DESARROLLO]` y deja el límite de memoria de web en el valor de la base.

```yaml
namespace: biblioteca-dev
resources:
  - namespace.yaml
  - ../../base
labels:
  - pairs:
      entorno: desarrollo
    includeSelectors: true
replicas:
  - name: web
    count: 1
  - name: catalogo
    count: 1
patches:
  - path: patch-catalogo-texto.yaml
```

## 4.2. Overlay de producción

`overlays/produccion/` crea `biblioteca-prod`, añade `entorno: produccion`, fija 3 réplicas de web y 2 de catálogo, aplica el texto `[PRODUCCION]` y duplica el límite de memoria de web a 256Mi.

```yaml
namespace: biblioteca-prod
replicas:
  - name: web
    count: 3
  - name: catalogo
    count: 2
patches:
  - path: patch-catalogo-texto.yaml
  - path: patch-web-memoria.yaml
```

## 4.3. Parches

El parche del texto es un strategic merge sobre el contenedor `catalogo`; reemplaza la lista `args` completa, que es lo que interesa. El de memoria solo declara `limits.memory`; el resto de `resources` se conserva porque el merge es por mapa.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  template:
    spec:
      containers:
        - name: web
          resources:
            limits:
              memory: 256Mi
```

# 5. Makefile

## 5.1. Variables y validación

El Makefile define `ENTORNO ?= desarrollo`, la lista de entornos válidos, `KUBECTL ?= kubectl` y el namespace correspondiente. La validación con `$(error)` detiene cualquier objetivo si el valor no es `desarrollo` o `produccion`, antes de llamar a `kubectl`. `help` es el objetivo por defecto mediante `.DEFAULT_GOAL`.

```make
ENTORNO ?= desarrollo
ENTORNOS_VALIDOS := desarrollo produccion
KUBECTL ?= kubectl
ifeq ($(filter $(ENTORNO),$(ENTORNOS_VALIDOS)),)
$(error ENTORNO no válido: '$(ENTORNO)'. Usa ENTORNO=desarrollo o ENTORNO=produccion)
endif
ifeq ($(ENTORNO),produccion)
NAMESPACE := biblioteca-prod
else
NAMESPACE := biblioteca-dev
endif
```

## 5.2. Objetivos

| Objetivo | Implementación | Detalle |
| --- | --- | --- |
| `help` | `echo` de la ayuda | Objetivo por defecto |
| `ver` | `kubectl kustomize $(OVERLAY)` | No aplica nada |
| `validar` | `kubectl kustomize` de desarrollo y producción | Falla si un recurso no existe |
| `deploy` | `kubectl apply -k` y `kubectl rollout status` | Espera a web y catálogo |
| `test` | Pod `curlimages/curl`, `kubectl exec` y borrado | Falla si `curl` no responde |
| `estado` | `kubectl get deployments,services -A -l part-of=biblioteca` | Todos los namespaces |
| `borrar` | `kubectl delete -k` | Incluye el Namespace |
| `todo` | `validar deploy test` | En ese orden |

Los ocho objetivos están en `.PHONY`. `deploy` depende de `validar`, de modo que un despliegue directo también valida antes de aplicar.

## 5.3. Detalles de implementación

- **Espera real:** se usa `kubectl rollout status`, no `kubectl wait --for=condition=available`. La condición `available` puede cumplirse con Pods antiguos durante un rolling update; `rollout status` espera a que la actualización termine.
- **Test autocontenido:** el Pod temporal se crea con `sleep 300`, se espera a `Ready`, se ejecuta `sh -c` con `curl` y `set -e`, y se fuerza su borrado con `--grace-period=0 --force`. Así el objetivo no deja Pods colgando ni espera 30 segundos por la terminación.
- **Fallo propagado:** si `curl` devuelve un código distinto de 0, `kubectl exec` devuelve ese código y `make test` falla; no se oculta el error.
- **Namespace en `borrar`:** como el overlay incluye el objeto `Namespace`, `kubectl delete -k` elimina el namespace y, con él, todos sus objetos.

# 6. Comprobaciones

## 6.1. Matriz de comprobaciones

| # | Comprobación | Resultado observado | Evidencia |
| --- | --- | --- | --- |
| 1 | `make todo` en desarrollo y producción | dos namespaces y cuatro Deployments conviviendo | `terminal-todo-desarrollo.png`, `terminal-todo-produccion.png` |
| 2 | `make test` en cada entorno | `[DESARROLLO]` y `[PRODUCCION]` | `terminal-test-desarrollo.png`, `terminal-test-produccion.png` |
| 3 | `make estado` | 1/1 y 3/2 réplicas | `terminal-estado.png` |
| 4 | `make ver ENTORNO=produccion` | límite de web 128Mi → 256Mi | `terminal-ver-produccion-memoria.png` |
| 5 | Cambio de versión de nginx en la base | 1.28.0-alpine en los dos entornos y en los Pods | `terminal-cambio-version.png`, `terminal-cambio-version-pods.png` |
| 6 | Recurso inexistente en `resources` | `make validar` falla con código 2 | `terminal-validar-error.png` |
| 7 | `make borrar` en los dos entornos | sin namespaces ni recursos | `terminal-borrar.png` |

## 6.2. Comprobación 1: las dos variantes a la vez

La primera ejecución se hizo sobre un clúster sin los namespaces de la biblioteca. `make todo` creó `biblioteca-dev` y `make todo ENTORNO=produccion` creó `biblioteca-prod`; ninguno de los dos tocó los objetos del otro. Las capturas corresponden a una ejecución completa posterior sobre el mismo clúster, por eso los recursos aparecen como `unchanged`; las dos variantes siguen desplegadas y el test final pasa.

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
```

![make todo en desarrollo](figures/terminal-todo-desarrollo.png "terminal")

![make todo en producción](figures/terminal-todo-produccion.png "terminal")

## 6.3. Comprobación 2: texto correcto en cada entorno

El Pod temporal consulta los Services por su nombre DNS dentro del namespace. El texto del catálogo procede del parche de cada overlay, no de un manifiesto duplicado.

```zsh
make test
--- web ---
HTTP 200
<title>Welcome to nginx!</title>
--- catalogo ---
[DESARROLLO] Catálogo de la Biblioteca de Villanorte

make test ENTORNO=produccion
--- web ---
HTTP 200
<title>Welcome to nginx!</title>
--- catalogo ---
[PRODUCCION] Catálogo de la Biblioteca de Villanorte
```

![make test en desarrollo](figures/terminal-test-desarrollo.png "terminal")

![make test en producción](figures/terminal-test-produccion.png "terminal")

## 6.4. Comprobación 3: réplicas por entorno

`make estado` filtra por `part-of=biblioteca` en todos los namespaces. Desarrollo queda en 1/1 para web y catálogo; producción, en 3/3 y 2/2.

```zsh
NAMESPACE         NAME                       READY   UP-TO-DATE   AVAILABLE
biblioteca-dev    deployment.apps/catalogo   1/1     1            1
biblioteca-dev    deployment.apps/web        1/1     1            1
biblioteca-prod   deployment.apps/catalogo   2/2     2            2
biblioteca-prod   deployment.apps/web        3/3     3            3
```

![make estado con las dos variantes](figures/terminal-estado.png "terminal")

## 6.5. Comprobación 4: memoria de web duplicada

La base fija `128Mi`; el parche de producción lo sube a `256Mi` sin tocar el CPU ni el request. `make ver` genera el YAML final y el `grep` muestra solo el bloque relevante.

```zsh
grep -n -B2 -A1 'memory: 128Mi' base/web-deployment.yaml
28-            limits:
29-              cpu: 200m
30:              memory: 128Mi

make ver ENTORNO=produccion | grep -n -B2 -A1 'memory: 256Mi'
134-          limits:
135-            cpu: 200m
136:            memory: 256Mi
```

![Límite de memoria en la base y en producción](figures/terminal-ver-produccion-memoria.png "terminal")

## 6.6. Comprobación 5: una versión, dos entornos

La imagen se declara una sola vez en `base/web-deployment.yaml`. Se cambió de `1.27.5-alpine` a `1.28.0-alpine`, se aplicaron las dos variantes y se comprobó que los Pods de ambos namespaces ejecutan la nueva imagen. No se duplicó ningún manifiesto.

```zsh
grep -n 'image: nginx' base/web-deployment.yaml
19:          image: nginx:1.28.0-alpine

make ver ENTORNO=desarrollo | grep 'image: nginx'
      - image: nginx:1.28.0-alpine
make ver ENTORNO=produccion | grep 'image: nginx'
      - image: nginx:1.28.0-alpine
```

![Cambio de versión propagado a los dos overlays](figures/terminal-cambio-version.png "terminal")

![Pods con nginx:1.28.0-alpine en desarrollo y producción](figures/terminal-cambio-version-pods.png "terminal")

## 6.7. Comprobación 6: validación antes de desplegar

Se renombró `web-service.yaml` en una copia de trabajo para simular un error de escritura. `make validar` devolvió el código 2 y no aplicó nada; al restaurar el fichero, volvió a pasar.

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

![make validar detecta el recurso inexistente](figures/terminal-validar-error.png "terminal")

## 6.8. Comprobación 7: borrado completo

`make borrar` elimina los objetos del overlay y su Namespace. Después de ejecutarlo en los dos entornos, no quedan namespaces `biblioteca-*` ni recursos con `part-of=biblioteca`.

```zsh
make borrar
==> Borrando desarrollo del namespace biblioteca-dev
namespace "biblioteca-dev" deleted
...
OK: desarrollo eliminado

make borrar ENTORNO=produccion
...
OK: produccion eliminado

kubectl get ns | grep biblioteca || echo 'sin namespaces biblioteca-*'
sin namespaces biblioteca-*

kubectl get deployments,services -A -l part-of=biblioteca
No resources found
```

![Borrado de las dos variantes y comprobación final](figures/terminal-borrar.png "terminal")

## 6.9. Incidencias y ajustes

| Campo | Respuesta técnica |
| --- | --- |
| Síntoma (test) | La primera versión de `test` usaba `kubectl run --rm -i`; la salida no se mostraba y el objetivo parecía terminar sin probar nada. |
| Hipótesis (test) | El `-i` sin TTY no adjuntaba correctamente la salida del Pod. |
| Diagnóstico (test) | Se ejecutó el mismo comando a mano y se comprobó que el Pod terminaba, pero la salida se perdía. |
| Corrección (test) | Se creó el Pod con `sleep 300`, se esperó a `Ready` y se ejecutó `curl` con `kubectl exec`, que propaga la salida y el código de error. |
| Síntoma (deploy) | `deploy` podía terminar antes de que el rolling update estuviera completo. |
| Causa (deploy) | `kubectl wait --for=condition=available` consideraba disponible el Deployment mientras quedaban Pods antiguos. |
| Corrección (deploy) | Se sustituyó por `kubectl rollout status` para web y catálogo. |
| Síntoma (limpieza) | El borrado del Pod de prueba tardaba más de 30 segundos por la terminación grácil de `sleep 300`. |
| Corrección (limpieza) | `kubectl delete --grace-period=0 --force` en el Pod temporal, que es desechable. |

# 7. Respuestas a las preguntas

## 7.1. ¿Por qué el namespace se crea en cada variante y no en la base?

Porque el namespace representa el entorno, no la aplicación. La base debe ser reutilizable tal cual; si llevara `namespace: biblioteca-dev`, las dos variantes compartirían namespace y no podrían desplegarse a la vez. Al crear el `Namespace` en cada overlay, cada variante es autónoma, tiene sus propias políticas y se puede borrar sin afectar a la otra. En el código, `base/kustomization.yaml` no tiene la clave `namespace` y cada overlay fija la suya y aporta su `namespace.yaml`.

## 7.2. ¿Qué diferencia hay entre cambiar las réplicas con `replicas` y con un parche?

`replicas` es un transformador específico: se le indica el nombre del Deployment y el número, y solo cambia `spec.replicas`. Es corto, declarativo y difícil de romper. Un parche estratégico puede cambiar cualquier campo, pero hay que escribir la ruta completa y se corre el riesgo de tocar más de lo necesario o de que el merge no sea el esperado. En la práctica se usó `replicas` para 1/1 y 3/2, y parches solo para lo que no tiene transformador: los `args` del catálogo y `limits.memory` de web.

## 7.3. Si mañana hubiera un entorno de pruebas, ¿qué ficheros crearías y cuáles no tocarías?

Crearía `overlays/pruebas/` con su `kustomization.yaml`, su `namespace.yaml` (`biblioteca-test`) y los parches propios: texto `[PRUEBAS]`, réplicas y memoria. No tocaría `base/`, `overlays/desarrollo/` ni `overlays/produccion/`; seguirían siendo válidos y podrían desplegarse a la vez. En el `Makefile` habría que añadir `pruebas` a `ENTORNOS_VALIDOS` y a la traducción de `ENTORNO` a namespace; es la única pieza con una lista cerrada. Con muchos entornos, sustituiría el `ifeq` por una convención `biblioteca-$(ENTORNO)`.

# 8. Git y entrega

El repositorio se organiza con un commit por parte y una etiqueta final `lab-biblioteca`:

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

La etiqueta se crea con `git tag -a lab-biblioteca -m "Entrega del laboratorio Biblioteca Municipal"`. El repositorio incluye el README del laboratorio, los diagramas en SVG/PNG, las capturas y este informe en PDF y DOCX.

# 9. Conclusión

La aplicación se despliega en los dos entornos con `make todo` y convive sin conflictos. Las comprobaciones confirman que el namespace, las réplicas, el texto y la memoria cambian por overlay, que la versión de nginx se propaga desde un único fichero y que `make validar` detecta un recurso inexistente antes de aplicar. El borrado deja el clúster limpio.

Como limitaciones, los Services son `ClusterIP` y no hay Ingress, persistencia ni un catálogo real; `http-echo` es un mock. Para un entorno real añadiría un Ingress con TLS, un pipeline de validación en CI, `NetworkPolicy`, un catálogo con base de datos y un `HorizontalPodAutoscaler` en producción. También movería la lista de entornos del Makefile a una convención de nombres para no editarla con cada variante nueva.

# 10. Referencias

1. Kubernetes. *Deployments*. https://kubernetes.io/docs/concepts/workloads/controllers/deployment/ (consultado el 10/12/2026).
2. Kubernetes. *Services*. https://kubernetes.io/docs/concepts/services-networking/service/ (consultado el 10/12/2026).
3. Kubernetes. *Kustomize*. https://kubernetes.io/docs/tasks/manage-kubernetes-objects/kustomization/ (consultado el 10/12/2026).
4. Kustomize. *kustomization.yaml reference*. https://kubectl.docs.kubernetes.io/references/kustomize/kustomization/ (consultado el 10/12/2026).
5. GNU Make. *GNU Make Manual*. https://www.gnu.org/software/make/manual/ (consultado el 10/12/2026).
6. k3d. *k3d documentation*. https://k3d.io/ (consultado el 10/12/2026).

# Anexos

## Anexo A. Manifiestos completos de la base

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  labels:
    app.kubernetes.io/name: web
spec:
  replicas: 2
  selector:
    matchLabels:
      app.kubernetes.io/name: web
  template:
    metadata:
      labels:
        app.kubernetes.io/name: web
    spec:
      containers:
        - name: web
          image: nginx:1.28.0-alpine
          ports:
            - name: http
              containerPort: 80
              protocol: TCP
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 200m
              memory: 128Mi
          readinessProbe:
            httpGet:
              path: /
              port: http
            initialDelaySeconds: 2
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /
              port: http
            initialDelaySeconds: 5
            periodSeconds: 10
---
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  type: ClusterIP
  selector:
    app.kubernetes.io/name: web
  ports:
    - name: http
      port: 80
      targetPort: http
      protocol: TCP
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: catalogo
  labels:
    app.kubernetes.io/name: catalogo
spec:
  replicas: 2
  selector:
    matchLabels:
      app.kubernetes.io/name: catalogo
  template:
    metadata:
      labels:
        app.kubernetes.io/name: catalogo
    spec:
      containers:
        - name: catalogo
          image: hashicorp/http-echo:1.0.0
          args:
            - "-text=Catálogo de la Biblioteca de Villanorte"
            - "-listen=:5678"
          ports:
            - name: http
              containerPort: 5678
              protocol: TCP
          resources:
            requests:
              cpu: 25m
              memory: 32Mi
            limits:
              cpu: 100m
              memory: 64Mi
---
apiVersion: v1
kind: Service
metadata:
  name: catalogo
spec:
  type: ClusterIP
  selector:
    app.kubernetes.io/name: catalogo
  ports:
    - name: http
      port: 80
      targetPort: 5678
      protocol: TCP
---
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - web-deployment.yaml
  - web-service.yaml
  - catalogo-deployment.yaml
  - catalogo-service.yaml

labels:
  - pairs:
      part-of: biblioteca
    includeSelectors: true
```

## Anexo B. Overlay de producción completo

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: biblioteca-prod

resources:
  - namespace.yaml
  - ../../base

labels:
  - pairs:
      entorno: produccion
    includeSelectors: true

replicas:
  - name: web
    count: 3
  - name: catalogo
    count: 2

patches:
  - path: patch-catalogo-texto.yaml
  - path: patch-web-memoria.yaml
---
apiVersion: v1
kind: Namespace
metadata:
  name: biblioteca-prod
  labels:
    part-of: biblioteca
    entorno: produccion
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: catalogo
spec:
  template:
    spec:
      containers:
        - name: catalogo
          args:
            - "-text=[PRODUCCION] Catálogo de la Biblioteca de Villanorte"
            - "-listen=:5678"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  template:
    spec:
      containers:
        - name: web
          resources:
            limits:
              memory: 256Mi
```

## Anexo C. Makefile (fragmento esencial)

El fichero completo está en `k8s/labs/biblioteca/Makefile`. Este fragmento resume las variables, la validación y los objetivos; la lógica de `test` se ha acortado para que quepa en el informe.

```make
SHELL := /bin/bash
.DEFAULT_GOAL := help
ENTORNO ?= desarrollo
ENTORNOS_VALIDOS := desarrollo produccion
KUBECTL ?= kubectl

ifeq ($(filter $(ENTORNO),$(ENTORNOS_VALIDOS)),)
$(error ENTORNO no válido: '$(ENTORNO)')
endif

ifeq ($(ENTORNO),produccion)
NAMESPACE := biblioteca-prod
else
NAMESPACE := biblioteca-dev
endif

OVERLAY := overlays/$(ENTORNO)

.PHONY: help ver validar deploy test estado borrar todo

help:
	@echo "Uso: make <objetivo> [ENTORNO=desarrollo|produccion]"

ver:
	@$(KUBECTL) kustomize $(OVERLAY)

validar:
	@$(KUBECTL) kustomize overlays/desarrollo >/dev/null
	@$(KUBECTL) kustomize overlays/produccion >/dev/null
	@echo "OK: las dos variantes se generan sin errores"

deploy: validar
	@$(KUBECTL) apply -k $(OVERLAY)
	@$(KUBECTL) rollout status deployment/web -n $(NAMESPACE) --timeout=180s
	@$(KUBECTL) rollout status deployment/catalogo -n $(NAMESPACE) --timeout=180s

test:
	@$(KUBECTL) delete pod prueba-$(ENTORNO) -n $(NAMESPACE) --ignore-not-found --grace-period=0 --force || true
	@$(KUBECTL) run prueba-$(ENTORNO) -n $(NAMESPACE) --image=curlimages/curl:8.12.1 --restart=Never --command -- sleep 300
	@$(KUBECTL) wait --for=condition=Ready pod/prueba-$(ENTORNO) -n $(NAMESPACE) --timeout=90s
	@$(KUBECTL) exec -n $(NAMESPACE) prueba-$(ENTORNO) -- sh -c "curl -fsS http://web/; curl -fsS http://catalogo/"
	@$(KUBECTL) delete pod prueba-$(ENTORNO) -n $(NAMESPACE) --ignore-not-found --grace-period=0 --force || true

estado:
	@$(KUBECTL) get deployments,services --all-namespaces -l part-of=biblioteca

borrar:
	@$(KUBECTL) delete -k $(OVERLAY) --ignore-not-found --timeout=120s

todo: validar deploy test
```

## Anexo D. Reproducción desde cero

```zsh
# Clúster de laboratorio (ejemplo con k3d)
k3d cluster create biblioteca --agents 1

# Validar y desplegar las dos variantes
make validar
make todo
make todo ENTORNO=produccion

# Comprobar y limpiar
make estado
make borrar
make borrar ENTORNO=produccion
```

<style>
/* Estilo solicitado: bloques Dracula y esquinas rectas */
pre {
  background: #282A36 !important;
  border: 1px solid #44475A !important;
  border-radius: 0 !important;
}
pre code {
  border-radius: 0 !important;
}
.language-zsh .hljs-built_in {
  color: #50FA7B !important;
}
figure img,
figure.terminal img {
  border-radius: 0 !important;
}
</style>
