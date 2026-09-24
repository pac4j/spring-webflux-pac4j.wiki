See the [pac4j release notes](http://www.pac4j.org/docs/release-notes.html) as well.

**3.0.1**:
- Bug fixes for callbacks without a request body, session renewal and destruction, and execution of synchronous pac4j logic on worker threads.

**3.0.0**:
- Upgrade to pac4j v6
- Implemented the `SpringWebfluxWebContext.getRequestContent()` method

**2.0.0**:
- Upgrade to JDK 17 and Spring 6

**1.2.0**:
- Improve the smart builder for the `SecurityFilter`

**1.1.0**:
- Time tracking on the security filter and callback/logout controllers
- Implement `destroySession` and `renewSession` for the `SpringWebfluxSessionStore`
- Advanced builder for the `SecurityFilter`
- Use `SessionStoreFactory` capability

**1.0.0**:

- First version based on pac4j v5.4 and Spring Webflux v5.3
