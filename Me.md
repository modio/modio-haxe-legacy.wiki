# getAuthenticatedUser

```haxe
getAuthenticatedUser(callback:(response_code:Int, user:Dynamic)):Int
```

Get the authenticated user details.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| callback | `(response_code:Int, user:Dynamic)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mods          | `Dynamic` | [[User]] object returned. |
| response_code | `Int` | [[Response Code]] returned from the mod.io API. |