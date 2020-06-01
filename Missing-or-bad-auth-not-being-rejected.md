# Potential causes

## Envoy not intercepting

### Direct proxy

* ext-authz configuration

### Sidecar

* listener must be configured for intercept
* ext-authz configuration

## Invalid requests are being checked and allowed

* Remote Service configured for fail open
* Envoy not configured for RBAC checks
