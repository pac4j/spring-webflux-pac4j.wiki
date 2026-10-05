You need to define a callback endpoint using the `CallbackController` only for web applications (that is for `IndirectClient`). The callback endpoint must not be protected.

**>> Read the [documentation](http://www.pac4j.org/docs/callback-endpoint.html) to understand its behavior and the available options.**

While getters/setters can be used to define the options, the `pac4j.callback.*` properties can also be used. The additional `pac4j.callback.path` property (optional) allows to define the URL path of which the callback controller is triggered (`/callback` by default). This needs to match what you have registered with your identity provider.

The callback request body is read before the callback logic runs: it is available via `getRequestContent()` and, for URL-encoded forms, via the request parameters (query parameters take precedence). Its size is limited to **262144 bytes (256 KiB)** by default; larger requests receive an HTTP 413 error. Use the `pac4j.callback.maxBodySize` property (in bytes) or the `setMaxBodySize(int)` method to change this limit.

The `CallbackController` must be defined by class scanning:

#### Spring configuration class:

```java
@ComponentScan(basePackages = "org.pac4j.springframework.web")
```

The default internal components of the `CallbackController` are: `SpringWebfluxSessionStore`, `SpringWebfluxHttpActionAdapter.INSTANCE`, `DefaultCallbackLogic.INSTANCE` and `SpringWebfluxWebContextFactory.INSTANCE`.
