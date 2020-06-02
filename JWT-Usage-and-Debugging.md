## JWT Overview

JWT verification and authentication is handled by Envoy using its [JWT Authentication Filter](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/security/jwt_authn_filter). 

Once authenticated, the Envoy ext-authz filter sends the request headers and JWT to apigee-remote-service-envoy. It matches the JWT's `api_product_list` and `scope` claims against Apigee API Products to authorize it against the target of the request.

## Creating Apigee JWT tokens

Apigee JWT Tokens can be created using the CLI:

```
apigee-remote-service-cli token create -c config.yaml --id $KEY --secret $SECRET
```

Or by using the standard OAuth token endpoint. Curl example:
```
curl https://org-env.apigee.net/remote-service/token -d '{"client_id":"myclientid","client_secret":"myclientsecret","grant_type":"client_credentials"}' -H "Content-type: application/json"
```
(Note: the Content-type header is required.)

## Using the JWT token

Once you have the token, you simply pass it to Envoy in the Authorization header. Example:

```
curl localhost:8080/httpbin/headers -i -H "Authorization:Bearer $TOKEN"
```

## JWT token failure

#### Envoy rejection

If Envoy rejects the token, you may see a message like:
```
Jwks remote fetch is failed
```

If so, ensure that your Envoy configuration contains a valid URI in the 
`remote_jwks` section, that it's reachable by Envoy, and that you properly
set the certificates when you installed the Apigee proxy. You should be able
to call the URI directly with a GET call and receive a valid JSON response.

Example:
```
curl --http1.1 https://theganyo1-eval-test.apigee.net/remote-service/certs
```
(Note: The --http1.1 flag is required for Apigee hybrid.)

Other messages from Envoy may look like:

- "Audiences in Jwt are not allowed"
- "Jwt issuer is not configured"

These are from requirements in your Envoy configuration that you may need to modify.

#### Inspect your token

You can use the CLI to inspect your token. Example
```
apigee-remote-service-cli -c config.yaml token inspect -f path/to/file
```

or
```
apigee-remote-service-cli -c config.yaml token inspect <<< $TOKEN
```

#### More debugging

See [Valid API Key fails](Valid-API-Key-fails) page
