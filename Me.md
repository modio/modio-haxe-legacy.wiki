# getAuthenticatedUser

```haxe
getAuthenticatedUser(callback:(response:Dynamic, user:Dynamic)):Int
```

Get the authenticated user details.

**SDK documentation:** [modioGetAuthenticatedUser](https://github.com/DBolical/modioSDK/wiki/Me-%28C-compatible%29#modiogetauthenticateduser)

**API documentation:** [Get Authenticated User](https://docs.mod.io/#get-authenticated-user)

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| callback | `(response:Dynamic, user:Dynamic)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mods     | `Dynamic` | [[User object]] returned. |
| response | `Dynamic` | [[Response object]] returned from the mod.io API. |