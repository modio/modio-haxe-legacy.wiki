User Authentication methods make possible handling user sessions. For more information about the methods wrapped please visit [User Authentication (C compatible)](https://github.com/DBolical/modioSDK/wiki/User-Authentication-%28C-compatible%29) documentation on the SDK wiki.

# emailRequest

```haxe
emailRequest(email:String, callback:(response:Dynamic)):Void
```

Requests a 5-digit security code to be sent via email. [emailExchange](#emailexchange) should be called after to complete the authentication process.

**SDK documentation:** [modioEmailRequest](https://github.com/DBolical/modioSDK/wiki/User-Authentication-%28C-compatible%29#modioemailrequest)

**API documentation:** [Authentication](https://docs.mod.io/#authentication)

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| email    | `String` | User's email. |
| callback | `(response:Dynamic)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `Dynamic` | [[Response object]] |

# emailExchange

```haxe
emailExchange(security_code:String, callback:(response:Dynamic)):Void
```

Exchanges the 5-digit code for an authentication token. The token is handled internally by the SDK.

**SDK documentation:** [modioEmailExchange](https://github.com/DBolical/modioSDK/wiki/User-Authentication-%28C-compatible%29#modioemailexchange)

**API documentation:** [Authentication](https://docs.mod.io/#authentication)

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| security_code | `String` | 5-digit code sent to users via email when `emailRequest` was called. |
| callback | `(response:Dynamic)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `Dynamic` | [[Response object]] returned from the mod.io API. |

# isLoggedIn

```haxe
isLoggedIn():Bool
```

Returns true if the user is logged in, otherwise returns false.

**SDK documentation:** [modioIsLoggedIn](https://github.com/DBolical/modioSDK/wiki/User-Authentication-%28C-compatible%29#modioisloggedin)

**API documentation:** [Authentication](https://docs.mod.io/#authentication)

# logout

```haxe
logout():Bool
```

Logs out the user from mod.io.

**SDK documentation:** [modioLogout](https://github.com/DBolical/modioSDK/wiki/User-Authentication-%28C-compatible%29#modiologout)

**API documentation:** [Authentication](https://docs.mod.io/#authentication)