# Biblioteca Municipal de Villanorte - Kustomize + Makefile
# Uso: make <objetivo> [ENTORNO=desarrollo|produccion]

SHELL := /bin/bash
.DEFAULT_GOAL := help

ENTORNO ?= desarrollo
ENTORNOS_VALIDOS := desarrollo produccion
KUBECTL ?= kubectl

# Validación temprana: evita desplegar en un entorno que no existe.
ifeq ($(filter $(ENTORNO),$(ENTORNOS_VALIDOS)),)
$(error ENTORNO no válido: '$(ENTORNO)'. Usa ENTORNO=desarrollo o ENTORNO=produccion)
endif

# Cada variante tiene su propio namespace; el nombre no se repite en la base.
ifeq ($(ENTORNO),produccion)
NAMESPACE := biblioteca-prod
else
NAMESPACE := biblioteca-dev
endif

OVERLAY := overlays/$(ENTORNO)

.PHONY: help ver validar deploy test estado borrar todo

help:
	@echo "Biblioteca Municipal de Villanorte - gestión con Kustomize"
	@echo ""
	@echo "Uso: make <objetivo> [ENTORNO=desarrollo|produccion]"
	@echo ""
	@echo "  make help                        Muestra esta ayuda (objetivo por defecto)"
	@echo "  make ver                         Muestra el YAML final de la variante"
	@echo "  make validar                     Genera las dos variantes sin aplicar nada"
	@echo "  make deploy                      Aplica la variante y espera a los Deployments"
	@echo "  make test                        Comprueba web y catalogo desde un Pod temporal"
	@echo "  make estado                      Muestra Deployments y Services de la aplicación"
	@echo "  make borrar                      Borra la variante indicada"
	@echo "  make todo                        Ejecuta validar, deploy y test"
	@echo ""
	@echo "Ejemplos:"
	@echo "  make todo                        # desarrollo (por defecto)"
	@echo "  make todo ENTORNO=produccion     # producción"
	@echo "  make ver ENTORNO=produccion      # YAML final de producción"

ver:
	@echo "==> YAML final de $(OVERLAY) (namespace $(NAMESPACE))"
	@$(KUBECTL) kustomize $(OVERLAY)

validar:
	@echo "==> Generando overlays/desarrollo"
	@$(KUBECTL) kustomize overlays/desarrollo >/dev/null
	@echo "==> Generando overlays/produccion"
	@$(KUBECTL) kustomize overlays/produccion >/dev/null
	@echo "OK: las dos variantes se generan sin errores"

deploy: validar
	@echo "==> Aplicando $(ENTORNO) en el namespace $(NAMESPACE)"
	@$(KUBECTL) apply -k $(OVERLAY)
	@echo "==> Esperando a que web y catalogo estén listos"
	@$(KUBECTL) rollout status deployment/web -n $(NAMESPACE) --timeout=180s
	@$(KUBECTL) rollout status deployment/catalogo -n $(NAMESPACE) --timeout=180s
	@echo "OK: $(ENTORNO) desplegado en $(NAMESPACE)"

test:
	@echo "==> Probando los Services de $(ENTORNO) desde un Pod temporal"
	@$(KUBECTL) delete pod prueba-$(ENTORNO) -n $(NAMESPACE) --ignore-not-found --grace-period=0 --force >/dev/null 2>&1 || true
	@$(KUBECTL) run prueba-$(ENTORNO) -n $(NAMESPACE) \
		--image=curlimages/curl:8.12.1 --restart=Never --command -- sleep 300 >/dev/null
	@$(KUBECTL) wait --for=condition=Ready pod/prueba-$(ENTORNO) \
		-n $(NAMESPACE) --timeout=90s >/dev/null
	@$(KUBECTL) exec -n $(NAMESPACE) prueba-$(ENTORNO) -- \
		sh -c "set -e; echo '--- web ---'; curl --retry 5 --retry-delay 2 --retry-all-errors -fsS -o /dev/null -w 'HTTP %{http_code}\n' http://web/; curl --retry 5 --retry-delay 2 --retry-all-errors -fsS http://web/ | grep -o '<title>[^<]*</title>'; echo '--- catalogo ---'; curl --retry 5 --retry-delay 2 --retry-all-errors -fsS http://catalogo/; echo"
	@$(KUBECTL) delete pod prueba-$(ENTORNO) -n $(NAMESPACE) --ignore-not-found --grace-period=0 --force >/dev/null 2>&1 || true
	@echo "OK: web y catalogo responden en $(ENTORNO)"

estado:
	@echo "==> Deployments y Services con la etiqueta part-of=biblioteca"
	@$(KUBECTL) get deployments,services --all-namespaces -l part-of=biblioteca

borrar:
	@echo "==> Borrando $(ENTORNO) del namespace $(NAMESPACE)"
	@$(KUBECTL) delete -k $(OVERLAY) --ignore-not-found --timeout=120s
	@echo "OK: $(ENTORNO) eliminado"

todo: validar deploy test
