## apigee-remote-service-envoy

A Prometheus metrics endpoint is available at `:5001/metrics`. 

(Note: The port is configurable.)

## Envoy

Envoy [statistics](https://www.envoyproxy.io/docs/envoy/latest/operations/admin).

## Apigee

Apigee makes extensive [analytics](https://docs.apigee.com/api-platform/analytics/analytics-services-overview) available. This includes gathering request statistics from Envoy. Apigee reports Envoy requests for an API Product as the API Product name.