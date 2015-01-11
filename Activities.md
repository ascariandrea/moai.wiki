# Actvities

## LoginActivity

The `MoaiLoginActivity` is build to simplify the social login. It has a complete management for the principals Socials Logins (Facebook, Twitter and GooglePlus) and you can decide which include and which not.

The logic of this `Activity` is based on the switching of two fragments, a fragment for select the desired login and one to serve a static view while the user is logging in.

You can handler the different login authentication with the methods listed below:

```java
// for Facebook Open Session
protected void onFbSessionOpen(Session session);

// for Twitter Authorization
public abstract boolean isTwitterLoginEnabled();
protected void onTwitterAuthorization(AccessToken accessToken);

// for Google Plus
public void onGooglePlusAuth(String token) {}
public abstract boolean isGooglePlusLoginEnabled();
```

N.B.: At this time there isn't a method to disable facebook login integration, but you can leave the method `onFbSessionOpen` implementation empty.

You can find a working example in the [sample login](https://github.com/ascariandrea/moai/tree/master/sample/src/main/java/com/ascariandrea/afw/samples/login) folder