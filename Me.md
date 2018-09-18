# getAuthenticatedUser

```haxe
getAuthenticatedUser(callback:(response:Dynamic, user:Dynamic)):Int
```

Get the authenticated user details.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| callback | `(response:Dynamic, user:Dynamic)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mods     | `Dynamic` | [[User object]] returned. |
| response | `Dynamic` | [[Response object]] returned from the mod.io API. |