### 3.0.1 -> 3.0.2

- The request bodies read by the `CallbackController`, `LogoutController` and `SecurityFilter` are limited to 256 KiB by default: raise the `maxBodySize` limits if you expect larger requests (big SAML responses, large forms on protected URLs).
- The server name, port and scheme are now computed from the request URI (and no longer from the local address): behind a reverse proxy, enable the forwarded headers handling (`server.forward-headers-strategy`) to keep correct callback URLs.
- The `callbackLogic` and `logoutLogic` defined on the controllers now take precedence over those of the `Config`.

### -> 3.x

pac4j v6 is now required.

### -> 2.x

Spring framework 6 and JDK 17 are now required.

