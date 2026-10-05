You can protect (authentication + authorization) the URLs of your web application/services by using the `SecurityFilter`.

**>> Read the [documentation](http://www.pac4j.org/docs/security-filter.html) to understand its behavior and the available options.**

#### Spring configuration class example:

``` java
@Configuration
@ComponentScan(basePackages = "org.pac4j.springframework.web")
public class ApplicationConfig {

    @Bean
    public WebFilter securityFilter() {
        return new SecurityFilter(config(), "MyClient", null, "securitypath");
    }

    @Bean
    public Config config() {
        ...
        final Clients clients = new Clients("http://localhost:8080/callback", ...);
        final Config config = new Config(clients);
        final PathMatcher matcher = new PathMatcher().excludePaths("/", "/callback", "/logout");
        config.addMatcher("securitypath", matcher);
        return config;
    }
}

```

Notice that you can also use the smart builder (which accepts almost any parameter type and number):

```java
    @Bean
    public WebFilter securityFilter() {
        return SecurityFilter.build(config(), "MyClient", new PathMatcher().includePath("securitypath"));
    }
```

#### Request bodies

The `SecurityFilter` reads and parses the URL-encoded form requests it processes (even if they do not target pac4j) so that their parameters (like the CSRF token) are available to pac4j. The body remains readable by the downstream handlers. Other request bodies are not read.

The form size is limited to **262144 bytes (256 KiB)** by default; larger requests receive an HTTP 413 error. Use the `setMaxBodySize(int)` method to change this limit:

```java
    @Bean
    public WebFilter securityFilter() {
        final SecurityFilter filter = new SecurityFilter(config(), "MyClient");
        filter.setMaxBodySize(1024 * 1024);
        return filter;
    }
```

#### Reverse proxy

The server name, port and scheme are computed from the request URI. Behind a reverse proxy, enable the forwarded headers handling for your trusted proxy: with Spring Boot, set the `server.forward-headers-strategy` property to `framework` (Spring's `ForwardedHeaderTransformer`) or `native` (Reactor Netty).

The default internal components of the `SecurityFilter` are: `SpringWebfluxSessionStore`, `SpringWebfluxHttpActionAdapter.INSTANCE`, `DefaultSecurityLogic.INSTANCE` and `SpringWebfluxWebContextFactory.INSTANCE`.
