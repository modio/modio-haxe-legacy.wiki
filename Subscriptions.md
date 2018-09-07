# subscribeToMod

```haxe
subscribeToMod(mod_id:Int, callback:(response_code:Int)):Void
```

Subscribe the authenticated user to a corresponding mod.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id          | `Int` | Mod's unique identifier. |
| callback    | `(response_code:Int)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response_code | `Int` | [[Response Code]] returned from the mod.io API. |

# unsubscribeFromMod

```haxe
unsubscribeFromMod(mod_id:Int, callback:(response_code:Int)):Void
```

Unsubscribe the authenticated user from the corresponding mod.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id          | `Int` | Mod's unique identifier. |
| callback    | `(response_code:Int)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response_code | `Int` | [[Response Code]] returned from the mod.io API. |