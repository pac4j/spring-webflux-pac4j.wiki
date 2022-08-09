You can get the profile(s) of the authenticated user using the `ProfileManager`.

**>> Read the [documentation](http://www.pac4j.org/docs/profile-manager.html) of the `ProfileManager` component**.

Example:

```java
WebContext context = new SpringWebfluxWebContext(exchange);
SessionStore sessionStore = new SpringWebfluxSessionStore(exchange);
ProfileManager profileManager = new ProfileManager(context, sessionStore);
Optional<UserProfile> profile = manager.getProfile();
```
