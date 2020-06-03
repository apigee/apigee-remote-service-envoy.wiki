## apigee-remote-service-envoy

A Prometheus metrics endpoint is available at `:5001/metrics`. 

(The port is configurable.)

## Envoy

* [Admin interface](https://www.envoyproxy.io/docs/envoy/latest/operations/admin).
* [Stats](https://www.envoyproxy.io/docs/envoy/latest/configuration/observability/statistics)
* [Cluster stats](https://www.envoyproxy.io/docs/envoy/latest/configuration/upstream/cluster_manager/cluster_stats)

## Istio

* [Observability](https://istio.io/docs/tasks/observability/) tasks
* [Telemetry](https://istio.io/docs/ops/configuration/telemetry/) config

## Apigee

* [analytics](https://docs.apigee.com/api-platform/analytics/analytics-services-overview) available. 

apigee-remote-service-envoy sends request statistics to Apigee for analytics processing. 
Apigee reports these requests under the associated API Product name.