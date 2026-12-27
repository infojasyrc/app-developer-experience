## Makefile for backend (API service tasks)
## Conventions: targets use hyphenated verbs, documented with '##' for help discovery.

# .env.public for common environment variables (fallback when .env absent)
ENV_FILE                 = $(shell [ -e ".env" ] && echo ".env" || echo ".env.public")
include $(ENV_FILE)

CONTAINER_RUNTIME ?= docker
ifeq ($(filter $(CONTAINER_RUNTIME),docker podman container),)
$(error CONTAINER_RUNTIME must be docker, podman, or container)
endif

.DEFAULT_GOAL            := help

LOCAL_APP_FOLDER         = /usr/src/app

DB_URL                   = mongodb://$(DB_ROOT_USERNAME):$(DB_ROOT_PASSWORD)@localhost:$(DB_PORT)/?authSource=admin
DEFAULT_DB               = mongodb
TOKEN_SCRIPT_FILE        = ./scripts/get-token.sh

PROJECT_NAME             := $(PROJECT_NAME)
COMPOSE_PROJECT_NAME     := $(COMPOSE_PROJECT_NAME)
CONTAINER_COMPOSE           = $(CONTAINER_RUNTIME) compose
# Shared MongoDB lives in ../shared-services (shared with admin)
SHARED_SERVICES          = ../shared-services
PLATFORM                 := $(PLATFORM)
# For CI
IMAGE_NAME               ?= $(PROJECT_NAME)/$(COMPOSE_PROJECT_NAME)-api
IMAGE_TAG                ?= latest

DIR := "$$(pwd)"

# include dependencies and codebase to a container excluding local dependencies that could conflict with one from volumes
DEV_VOLUME_API = \
	-v $(DIR):$(LOCAL_APP_FOLDER) \
	-v $(LOCAL_APP_FOLDER)/node_modules \
	-v $(COMPOSE_PROJECT_NAME)-api-packages:$(LOCAL_APP_FOLDER)/node_modules

# Centralized phony target list (discovery + reduces duplication)
.PHONY: help docker-clean build-dev build-prod get-token interactive create-network create-volumes install-dependencies \
	audit-fix-dependencies lint unit-tests unit-tests-v2 watch-unit-tests-v2 \
	launch-db stop-db launch-local stop-local launch-local-dev stop-local-dev launch-local-prod stop-local-prod \
	launch-unleash stop-unleash reset-unleash seed-data clear-data reset-db \
	launch-keycloak stop-keycloak reset-keycloak \
	launch-oauth2-proxy stop-oauth2-proxy logs

docker-clean: ## 🧹 Remove this project's containers (COMPOSE_PROJECT_NAME-*) and dangling images
	@ids=$$($(CONTAINER_RUNTIME) ps -qa --filter "name=$(COMPOSE_PROJECT_NAME)"); \
	if [ -n "$$ids" ]; then printf '%s\n' $$ids | xargs $(CONTAINER_RUNTIME) rm -f; fi; \
	$(CONTAINER_RUNTIME) image prune --force

build-dev: ## 🛠️ Build development container image for API
	$(CONTAINER_RUNTIME) build --platform $(PLATFORM) --target development \
		-t $(PROJECT_NAME)/$(COMPOSE_PROJECT_NAME)-api-dev .

build-prod: ## 🛠️ Build production container image for API
	$(CONTAINER_RUNTIME) build --platform $(PLATFORM) \
		-t $(IMAGE_NAME):$(IMAGE_TAG) .

seed-data: ## 🌱 Seed users, headquarters and conferences directly via services (dev only)
	$(CONTAINER_RUNTIME) run -t --rm --workdir="$(LOCAL_APP_FOLDER)" \
		--platform $(PLATFORM) \
		--network $(COMPOSE_PROJECT_NAME)-network \
		--env-file .env \
		-e DB_HOST=$(COMPOSE_PROJECT_NAME)-db \
		$(DEV_VOLUME_API) \
		$(PROJECT_NAME)/$(COMPOSE_PROJECT_NAME)-api-dev /bin/ash -ci "yarn seed"

clear-data: ## 🗑️ Remove all seeded users, headquarters and conferences (dev only)
	$(CONTAINER_RUNTIME) run -t --rm --workdir="$(LOCAL_APP_FOLDER)" \
		--platform $(PLATFORM) \
		--network $(COMPOSE_PROJECT_NAME)-network \
		--env-file .env \
		-e DB_HOST=$(COMPOSE_PROJECT_NAME)-db \
		$(DEV_VOLUME_API) \
		$(PROJECT_NAME)/$(COMPOSE_PROJECT_NAME)-api-dev /bin/ash -ci "yarn clear"

get-token: ## 🔐 Retrieve Firebase auth token (ROLE=admin|user) Usage: make get-token ROLE=admin
	@if [ -z "$(EMAIL)" ] || [ -z "$(PASSWORD)" ]; then \
		echo "Error: EMAIL and PASSWORD must be set. Usage: make get-token EMAIL=your-email PASSWORD=your-password"; \
		exit 1; \
	fi;
	$(TOKEN_SCRIPT_FILE) $(EMAIL) $(PASSWORD)

interactive: ## 🚀 Run API standalone (healthcheck only, no DB)
	$(CONTAINER_RUNTIME) run -it --rm --workdir="$(LOCAL_APP_FOLDER)" \
		--platform $(PLATFORM) \
		$(DEV_VOLUME_API) \
		-p "${HTTP_PORT}:${HTTP_PORT}" \
		$(PROJECT_NAME)/$(COMPOSE_PROJECT_NAME)-api-dev /bin/ash

create-network: ## 🌐 Create shared container network if it does not exist
	@$(MAKE) --no-print-directory -C $(SHARED_SERVICES) create-network

create-volumes: ## 📦 Create external container volumes (incl. shared network + DB volume) if they do not exist
	@$(MAKE) --no-print-directory -C $(SHARED_SERVICES) create-volumes
	@echo "Checking and creating external volumes..."
	@$(CONTAINER_RUNTIME) volume inspect $(COMPOSE_PROJECT_NAME)-api-packages >/dev/null 2>&1 || \
		(echo "Creating volume: $(COMPOSE_PROJECT_NAME)-api-packages" && $(CONTAINER_RUNTIME) volume create $(COMPOSE_PROJECT_NAME)-api-packages)
	@$(CONTAINER_RUNTIME) volume inspect $(COMPOSE_PROJECT_NAME)-prometheus-data >/dev/null 2>&1 || \
		(echo "Creating volume: $(COMPOSE_PROJECT_NAME)-prometheus-data" && $(CONTAINER_RUNTIME) volume create $(COMPOSE_PROJECT_NAME)-prometheus-data)
	@$(CONTAINER_RUNTIME) volume inspect $(COMPOSE_PROJECT_NAME)-grafana-data >/dev/null 2>&1 || \
		(echo "Creating volume: $(COMPOSE_PROJECT_NAME)-grafana-data" && $(CONTAINER_RUNTIME) volume create $(COMPOSE_PROJECT_NAME)-grafana-data)

install-dependencies: ## 📦 Install node packages into dev volume
	$(CONTAINER_RUNTIME) run -t --rm --workdir="$(LOCAL_APP_FOLDER)" \
		--platform $(PLATFORM) \
		$(DEV_VOLUME_API) \
		$(PROJECT_NAME)/$(COMPOSE_PROJECT_NAME)-api-dev /bin/ash -ci "yarn install"

audit-fix-dependencies: ## 🔍 Audit & fix critical/high vulnerabilities
	$(CONTAINER_RUNTIME) run -t --rm --workdir="$(LOCAL_APP_FOLDER)" \
		--platform $(PLATFORM) \
		$(DEV_VOLUME_API) \
		$(PROJECT_NAME)/$(COMPOSE_PROJECT_NAME)-api-dev /bin/ash -c "yarn run security:audit && yarn run security:fix"

lint: ## 🧹 Run lint checks
	$(CONTAINER_RUNTIME) run -t --rm --workdir="$(LOCAL_APP_FOLDER)" \
		--platform $(PLATFORM) \
		$(DEV_VOLUME_API) \
		$(PROJECT_NAME)/$(COMPOSE_PROJECT_NAME)-api-dev /bin/ash -ci "yarn run lint"

logs: ## 📜 Tail stack logs (all services, or app=<service> e.g. api, mongodb)
	@if [ ! -z "$(app)" ]; then \
		app="api"; \
	fi
	@echo "tailing logs for $(app)..."
	$(CONTAINER_RUNTIME) compose logs -f $(app)

unit-tests: unit-tests-v2 ## 🧪 Run all unit tests (Jest)

unit-tests-v2: ## 🧪 Run Jest unit tests (v2 NestJS)
	$(CONTAINER_RUNTIME) run -t --rm --workdir="$(LOCAL_APP_FOLDER)" \
		--platform $(PLATFORM) \
		$(DEV_VOLUME_API) \
		$(PROJECT_NAME)/$(COMPOSE_PROJECT_NAME)-api-dev /bin/ash -ci "yarn run test:unit-tests:v2"

watch-unit-tests-v2: ## 🧪 Run Jest unit tests in watch mode (v2 NestJS)
	$(CONTAINER_RUNTIME) run -it --rm --workdir="$(LOCAL_APP_FOLDER)" \
		--platform $(PLATFORM) \
		$(DEV_VOLUME_API) \
		$(PROJECT_NAME)/$(COMPOSE_PROJECT_NAME)-api-dev /bin/ash -ci "yarn run test:watch:v2"

launch-unleash: create-network ## 🚀 Launch feature toggles with unleash
	$(CONTAINER_RUNTIME) compose --env-file $(ENV_FILE) -f docker-compose/docker-compose.unleash.yml up

stop-unleash: ## 🛑 Stop feature toggle service
	$(CONTAINER_RUNTIME) compose --env-file $(ENV_FILE) -f docker-compose/docker-compose.unleash.yml down

reset-unleash: ## 🗑️ Stop unleash and remove its volume (required after upgrading postgres major version)
	$(CONTAINER_RUNTIME) compose --env-file $(ENV_FILE) -f docker-compose/docker-compose.unleash.yml down -v

launch-db: ## 🗄️ Launch shared database
	@$(MAKE) --no-print-directory -C $(SHARED_SERVICES) launch-db

stop-db: ## 🛑 Stop shared database
	@$(MAKE) --no-print-directory -C $(SHARED_SERVICES) stop-db

reset-db: ## 🗑️ Stop shared database and wipe its data volume
	@$(MAKE) --no-print-directory -C $(SHARED_SERVICES) reset-db

launch-local-dev: launch-db ## 🚀 Launch full dev stack (API + shared DB + Unleash + Keycloak SSO + Grafana SSO)
	$(CONTAINER_COMPOSE) --env-file $(ENV_FILE) \
		-f docker-compose/docker-compose.unleash.yml \
		-f docker-compose/docker-compose.keycloak.yml \
		-f docker-compose/docker-compose.oauth2-proxy.yml \
		-f docker-compose/docker-compose.tools.yml \
		-f docker-compose/docker-compose.local.dev.api.yml up -d

stop-local-dev: ## 🛑 Stop full dev stack (shared DB keeps running, see stop-db)
	$(CONTAINER_COMPOSE) --env-file $(ENV_FILE) \
		-f docker-compose/docker-compose.unleash.yml \
		-f docker-compose/docker-compose.keycloak.yml \
		-f docker-compose/docker-compose.oauth2-proxy.yml \
		-f docker-compose/docker-compose.tools.yml \
		-f docker-compose/docker-compose.local.dev.api.yml down

launch-local: launch-local-dev ## 🚀 ADE standard name for launch-local-dev

stop-local: stop-local-dev ## 🛑 ADE standard name for stop-local-dev

launch-local-prod: launch-db ## 🚀 Launch production-like stack locally (with shared DB)
	$(CONTAINER_COMPOSE) --env-file $(ENV_FILE) \
		-f docker-compose/docker-compose.unleash.yml \
		-f docker-compose/docker-compose.local.api.yml up

stop-local-prod: ## 🛑 Stop production-like local stack (shared DB keeps running)
	$(CONTAINER_COMPOSE) --env-file $(ENV_FILE) \
		-f docker-compose/docker-compose.unleash.yml \
		-f docker-compose/docker-compose.local.api.yml down

launch-oauth2-proxy: create-network ## 🔐 Launch oauth2-proxy SSO gateway for Unleash (requires Keycloak + Unleash running)
	$(CONTAINER_RUNTIME) compose --env-file $(ENV_FILE) \
		-f docker-compose/docker-compose.unleash.yml \
		-f docker-compose/docker-compose.keycloak.yml \
		-f docker-compose/docker-compose.oauth2-proxy.yml up

stop-oauth2-proxy: ## 🛑 Stop oauth2-proxy SSO gateway
	$(CONTAINER_RUNTIME) compose --env-file $(ENV_FILE) -f docker-compose/docker-compose.oauth2-proxy.yml down

launch-keycloak: create-network ## 🔐 Launch Keycloak IdP standalone
	$(CONTAINER_RUNTIME) compose --env-file $(ENV_FILE) -f docker-compose/docker-compose.keycloak.yml up

stop-keycloak: ## 🛑 Stop Keycloak IdP
	$(CONTAINER_RUNTIME) compose --env-file $(ENV_FILE) -f docker-compose/docker-compose.keycloak.yml down

reset-keycloak: ## 🗑️ Stop Keycloak and remove its data (re-imports realm on next start)
	$(CONTAINER_RUNTIME) compose --env-file $(ENV_FILE) -f docker-compose/docker-compose.keycloak.yml down -v

help: ## List available make targets
	@grep -hE '^[a-zA-Z0-9_.-]+:.*##' $(MAKEFILE_LIST) | awk -F':|##' '{printf "\033[36m%-30s\033[0m %s\n", $$1, $$3}' | sort
