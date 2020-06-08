The flow of a request through Envoy consists of:

1. authenticating and authorizing a request via External Auth Service
2. annotating the request with headers
3. evaluating the request via RBAC (optional)
4. generating analytics data via the Access Log Service.

[[https://raw.githubusercontent.com/wiki/apigee/apigee-remote-service-envoy/Envoy%20Request%20Flow.png]]

Note: If `auth: { reject_unauthorized: true }` is set in the [configuration](Configuration-file-options), the `ext_authz` filter will immediately reject unauthorized requests instead of passing them through to additional filters.