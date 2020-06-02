An HTTP proxy can be inserted by using the HTTP_PROXY and HTTPS_PROXY environment variables in the environment of the apigee-remote-service-envoy binary. When using these, the NO_PROXY environment variable can also be used to exclude specific hosts from being sent through the proxy.

```
HTTP_PROXY=http://[user]:[pass]@[proxy_ip]:[proxy_port]

HTTPS_PROXY=http://[user]:[pass]@[proxy_ip]:[proxy_port]

NO_PROXY=127.0.0.1,localhost
```

Remember that the proxy must be reachable from apigee-remote-service-envoy.