## apigee-remote-service-envoy

Adjust logging level. Valid levels: debug, info, warn, error.
```
-l, --log_level string   Logging level (default "info")
```

Emit log output as JSON records.
```
-j, --json_log           Log as JSON
```

All logging is to stderr and should be properly managed by the user.

## Envoy

* [Application Logging](https://www.envoyproxy.io/docs/envoy/latest/configuration/observability/application_logging)
* [Access logs](https://www.envoyproxy.io/docs/envoy/latest/configuration/observability/access_log/access_log)
* [Stackdriver logging with GKE](https://www.envoyproxy.io/docs/envoy/latest/configuration/observability/application_logging#stackdriver-logging-with-gke)