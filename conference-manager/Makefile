# Conference Manager: ADE reference child project (see .ade/README.md).
# This Makefile is the child's facade: it delegates to each component's Makefile.
# .env.public for common environment variables
ENV_FILE = $(shell [ -e ".env" ] && echo ".env" || echo ".env.public")

include $(ENV_FILE)

CONTAINER_RUNTIME ?= docker
ifeq ($(filter $(CONTAINER_RUNTIME),docker podman container),)
$(error CONTAINER_RUNTIME must be docker, podman, or container)
endif

.DEFAULT_GOAL := help # when you run make, it defaults to printing available commands

PROJECT_NAME         := $(PROJECT_NAME)
COMPOSE_PROJECT_NAME := $(COMPOSE_PROJECT_NAME)
# Available platforms: linux/amd64 | linux/arm64 | linux/x86_64
PLATFORM := $(PLATFORM)

# Components with a container image; shared-services only runs local resources (MongoDB)
COMPONENTS      = backend webapp admin
SHARED_SERVICES = shared-services
# The full local stack (API + Unleash + webapp + shared DB) is defined by the webapp
LOCAL_STACK     = webapp

.PHONY: help docker-clean build-all lint unit-tests launch stop

help: ## ❓ Show Conference Manager root targets (run make help in a component for its own)
	@grep -h -E '^[a-zA-Z_-]+:.*?## .*$$' $(MAKEFILE_LIST) | sort -u | awk 'BEGIN {FS = ":.*?## "}; {printf "\033[36m%-30s\033[0m %s\n", $$1, $$2}'

docker-clean: ## 🧹 Remove this project's containers (COMPOSE_PROJECT_NAME-*) and dangling images
	@ids=$$($(CONTAINER_RUNTIME) ps -qa --filter "name=$(COMPOSE_PROJECT_NAME)"); \
	if [ -n "$$ids" ]; then printf '%s\n' $$ids | xargs $(CONTAINER_RUNTIME) rm -f; fi; \
	$(CONTAINER_RUNTIME) image prune --force

build-all: ## 🏗️ Build the production image of every component
	@for component in $(COMPONENTS); do $(MAKE) --no-print-directory -C $$component build-prod || exit 1; done

lint: ## 🔍 Run lint in every component
	@for component in $(COMPONENTS); do $(MAKE) --no-print-directory -C $$component lint || exit 1; done

unit-tests: ## 🧪 Run unit tests in every component
	@for component in $(COMPONENTS); do $(MAKE) --no-print-directory -C $$component unit-tests || exit 1; done

launch: ## 🚀 Launch API, Unleash, webapp and the shared DB for local development
	@$(MAKE) --no-print-directory -C $(LOCAL_STACK) launch-local

stop: ## 🛑 Stop the local stack (the shared DB keeps running, see shared-services stop-db)
	@$(MAKE) --no-print-directory -C $(LOCAL_STACK) stop-local
