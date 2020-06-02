## Apigee Remote Service

The `apigee-remote-service-envoy` binary logging options: 
```
-l, --log_level string   Logging level (default "info")
```
Valid logging levels: debug, info, warn, error.

```
-j, --json_log           Log as JSON
```
If flag is included, emits log output as JSON records.

All logging is to stderr and should be properly managed by the user.

## Envoy

[Application Logging](https://www.envoyproxy.io/docs/envoy/latest/configuration/observability/application_logging)

[Access logs](https://www.envoyproxy.io/docs/envoy/latest/configuration/observability/access_log/access_log)
