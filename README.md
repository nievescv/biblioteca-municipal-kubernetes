# Biblioteca Municipal de Villanorte

Laboratorio de **Servicios de Red e Internet** (2.º ASIR): dos servicios internos en Kubernetes, una base Kustomize reutilizable, dos variantes de entorno y un `Makefile` que automatiza validación, despliegue, pruebas, estado y borrado.

![Arquitectura: Services hacia Deployments](k8s/labs/biblioteca/docs/diagramas/arquitectura-biblioteca.png)

## Qué contiene

```text
k8s/labs/biblioteca/
├── Makefile                 # help, ver, validar, deploy, test, estado, borrar, todo
├── README.md                # guía completa, 7 comprobaciones y respuestas
├── base/                    # 4 manifiestos + kustomization (sin namespace)
├── overlays/
│   ├── desarrollo/          # biblioteca-dev · 1/1 réplicas · parche [DESARROLLO]
│   └── produccion/          # biblioteca-prod · 3/2 réplicas · parche memoria 256Mi
├── docs/
│   ├── capturas/            # evidencias reales de las comprobaciones
│   └── diagramas/           # arquitectura y estructura Kustomize (SVG/PNG/HTML)
└── informe/                 # memoria técnica en PDF, DOCX y HTML
```

## Puesta en marcha

Requisitos: un clúster de Kubernetes accesible con `kubectl` (probado en k3d/k3s), GNU Make y Zsh (las recetas del Makefile se ejecutan con `/bin/bash`). No hace falta instalar Kustomize por separado: se usa `kubectl kustomize`.

```zsh
cd k8s/labs/biblioteca
make help                        # ayuda
make todo                        # desarrollo: validar + deploy + test
make todo ENTORNO=produccion     # producción
make estado                      # Deployments y Services de la aplicación
make borrar ENTORNO=produccion   # limpieza
```

## Comprobaciones realizadas

Salidas esenciales de las siete comprobaciones del enunciado, ejecutadas sobre un clúster k3d real. El detalle completo, con las capturas de terminal, está en el [README del laboratorio](k8s/labs/biblioteca/README.md).

### 1. Las dos variantes funcionan a la vez

```zsh
make todo
==> Aplicando desarrollo en el namespace biblioteca-dev
namespace/biblioteca-dev unchanged
service/catalogo unchanged
service/web unchanged
deployment.apps/catalogo unchanged
deployment.apps/web unchanged
deployment "web" successfully rolled out
deployment "catalogo" successfully rolled out
OK: desarrollo desplegado en biblioteca-dev

make todo ENTORNO=produccion
==> Aplicando produccion en el namespace biblioteca-prod
namespace/biblioteca-prod unchanged
service/catalogo unchanged
service/web unchanged
deployment.apps/catalogo unchanged
deployment.apps/web unchanged
deployment "web" successfully rolled out
deployment "catalogo" successfully rolled out
OK: produccion desplegado en biblioteca-prod
```

En la primera ejecución sobre un clúster limpio los objetos aparecen como `created` en lugar de `unchanged`.

### 2. `make test` muestra el texto correcto en cada entorno

```zsh
make test
==> Probando los Services de desarrollo desde un Pod temporal
--- web ---
HTTP 200
<title>Welcome to nginx!</title>
--- catalogo ---
[DESARROLLO] Catálogo de la Biblioteca de Villanorte
OK: web y catalogo responden en desarrollo

make test ENTORNO=produccion
==> Probando los Services de produccion desde un Pod temporal
--- web ---
HTTP 200
<title>Welcome to nginx!</title>
--- catalogo ---
[PRODUCCION] Catálogo de la Biblioteca de Villanorte
OK: web y catalogo responden en produccion
```

### 3. `make estado`: réplicas correctas en cada namespace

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

### 4. Memoria de web duplicada en producción (`make ver`)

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

El parche solo cambia `limits.memory`: el CPU sigue en `200m` y el request en `64Mi`.

### 5. Un cambio de versión en la base llega a los dos entornos

```zsh
grep -n 'image: nginx' base/web-deployment.yaml
19:          image: nginx:1.28.0-alpine

make ver ENTORNO=desarrollo | grep 'image: nginx'
      - image: nginx:1.28.0-alpine
make ver ENTORNO=produccion | grep 'image: nginx'
      - image: nginx:1.28.0-alpine

kubectl get pods -n biblioteca-dev -l app.kubernetes.io/name=web -o 'custom-columns=NAME:.metadata.name,IMAGE:.status.containerStatuses[0].image'
NAME                    IMAGE
web-655d9c966b-h54j4    docker.io/library/nginx:1.28.0-alpine

kubectl get pods -n biblioteca-prod -l app.kubernetes.io/name=web -o 'custom-columns=NAME:.metadata.name,IMAGE:.status.containerStatuses[0].image'
NAME                    IMAGE
web-86bfff47bc-j7pc9    docker.io/library/nginx:1.28.0-alpine
web-86bfff47bc-pwtzx    docker.io/library/nginx:1.28.0-alpine
web-86bfff47bc-wcqzx    docker.io/library/nginx:1.28.0-alpine
```

La imagen se declara una sola vez en `base/web-deployment.yaml`; no se tocó ningún overlay.

### 6. `make validar` falla antes de desplegar

Se renombró `web-service.yaml` en una copia de trabajo (`~/lab-biblioteca`):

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
service "catalogo" deleted from biblioteca-prod namespace
service "web" deleted from biblioteca-prod namespace
deployment.apps "catalogo" deleted from biblioteca-prod namespace
deployment.apps "web" deleted from biblioteca-prod namespace
OK: produccion eliminado

kubectl get ns | grep biblioteca || echo 'sin namespaces biblioteca-*'
sin namespaces biblioteca-*

kubectl get deployments,services -A -l part-of=biblioteca
No resources found
```

La explicación detallada y las respuestas a las preguntas del enunciado están en **[k8s/labs/biblioteca/README.md](k8s/labs/biblioteca/README.md)**.

## Documentación

- [README del laboratorio](k8s/labs/biblioteca/README.md): uso del Makefile, diseño, comprobaciones y respuestas.
- [Memoria técnica en PDF](k8s/labs/biblioteca/informe/informe.pdf) y [Word editable](k8s/labs/biblioteca/informe/informe.docx).
- [Diagrama de arquitectura](k8s/labs/biblioteca/docs/diagramas/arquitectura-biblioteca.png) y [estructura Kustomize](k8s/labs/biblioteca/docs/diagramas/estructura-kustomize.png).

## Tecnologías

Kubernetes · Kustomize · kubectl · GNU Make · nginx · hashicorp/http-echo · k3d/k3s · WSL2

---

**Autora:** Nieves Casado Vicente · 2.º ASIR · Servicios de Red e Internet · 2026
