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

Requisitos: un clúster de Kubernetes accesible con `kubectl` (probado en k3d/k3s), GNU Make y Bash. No hace falta instalar Kustomize por separado: se usa `kubectl kustomize`.

```bash
cd k8s/labs/biblioteca
make help                        # ayuda
make todo                        # desarrollo: validar + deploy + test
make todo ENTORNO=produccion     # producción
make estado                      # Deployments y Services de la aplicación
make borrar ENTORNO=produccion   # limpieza
```

La explicación detallada, las siete comprobaciones con sus salidas y las respuestas a las preguntas del enunciado están en **[k8s/labs/biblioteca/README.md](k8s/labs/biblioteca/README.md)**.

## Documentación

- [README del laboratorio](k8s/labs/biblioteca/README.md): uso del Makefile, diseño, comprobaciones y respuestas.
- [Memoria técnica en PDF](k8s/labs/biblioteca/informe/informe.pdf) y [Word editable](k8s/labs/biblioteca/informe/informe.docx).
- [Diagrama de arquitectura](k8s/labs/biblioteca/docs/diagramas/arquitectura-biblioteca.png) y [estructura Kustomize](k8s/labs/biblioteca/docs/diagramas/estructura-kustomize.png).

## Tecnologías

Kubernetes · Kustomize · kubectl · GNU Make · nginx · hashicorp/http-echo · k3d/k3s · WSL2

---

**Autora:** Nieves Casado Vicente · 2.º ASIR · Servicios de Red e Internet · 2026
