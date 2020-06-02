Debugging a 404 (Not Found) error on Istio can be frustrating. Hopefully this will give you a place to start tracking down where things may be going wrong.

## Wildcard Gateway conflict

There can be only one Gateway definition that uses a wildcard "*" hosts value. If you've deployed anything else that includes a wildcard Gateway, client calls will fail with a 404 status.

Example:

    $ istioctl get gateways
    GATEWAY NAME         HOSTS     NAMESPACE   AGE
    bookinfo-gateway     *         default     20s
    httpbin-gateway      *         default     3s

If so, you'll need to delete or change one of the conflicting gateways.

## Trace where the route is failing

Istio is like an onion (or, perhaps, an Ogre), it has layers. A systematic way to debug a 404 is to work outward from the target.

### The backend workload

Verify you can access the workload from the sidecar:

    kubectl exec $WORKLOAD_POD -c istio-proxy -- curl localhost:80/headers

### The backend sidecar

Set your service address and get the IP address of the workload pod.

    SERVICE=httpbin.default.svc.cluster.local:80
    POD_IP=$(kubectl get pod $WORKLOAD_POD -o jsonpath='{.status.podIP}')

Access the workload through the sidecar:

    kubectl exec $WORKLOAD_POD -c istio-proxy -- curl -v http://$SERVICE/headers --resolve "$SERVICE:$POD_IP"

Or, if Istio mTLS is enabled:

    kubectl exec $WORKLOAD_POD -c istio-proxy -- curl -v https://$SERVICE/headers --resolve "$SERVICE:$POD_IP" --key /etc/certs/key.pem --cert /etc/certs/cert-chain.pem --cacert /etc/certs/root-cert.pem --insecure

### The gateway (or a frontend sidecar):

Access the service from the gateway:

    kubectl -n istio-system exec $GATEWAY_POD -- curl -v http://$SERVICE/headers

Or, if Istio mTLS is enabled:

    kubectl -n istio-system exec $GATEWAY_POD -- curl -v https://$SERVICE/headers --key /etc/certs/key.pem --cert /etc/certs/cert-chain.pem --cacert /etc/certs/root-cert.pem --insecure
