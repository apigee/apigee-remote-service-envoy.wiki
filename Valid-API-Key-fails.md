# Probable causes

* Envoy cannot reach the remote service
* Your credentials are not valid
* Apigee API Product not configured for target and env

# Walkthrough

## Check your API Product on Apigee

#### Is it enabled for your environment (test vs prod)?

The product must be bound to the same environment as your Remote Service.

#### Is it bound to the target you're accessing?

Check the `Apigee remote service targets` section. Remember, the service name must be a fully qualified host name. If it's an Istio service, the name will be something like `helloworld.default.svc.cluster.local` - which represents the `helloworld` service in the `default` namespace.

#### Does the Resource Path match your request?

Remember, a path like `/` or `/**` will match any path. You may also use '*' or '**' wildcards for matching.

#### Do you have a Developer App?

The API Product must be bound to a Developer App to check it's keys.

#### Are you using a correct Consumer Key?

You must use a valid key from a Developer App connected to your API Product.

## Check your request

#### Are you passing the Consumer Key in the `x-api-key` header? 

Example:

    curl http://localhost/hello -H "x-api-key: wwTcvmHvQ7Dui2qwj43GlKJAOwmo"

## Check the Remote Service logs

#### Start the Remote Service with logging at the `debug` level

Use `-l debug` option on the command line.

#### Attempt to access your target and check the logs

Check the logs for a line that looks something like this:

    Resolve api: helloworld.default.svc.cluster.local, path: /hello, scopes: [scope1 scope2]
    Selected: [helloworld]
    Eliminated: [helloworld2 doesn't match path: /hello]

