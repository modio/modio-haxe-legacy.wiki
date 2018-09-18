# subscribeToMod

```haxe
subscribeToMod(mod_id:Int, callback:(response:Dynamic)):Void
```

Subscribe the authenticated user to a corresponding mod.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id   | `Int` | Mod's unique identifier. |
| callback | `(response:Dynamic)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `Dynamic` | [[Response object]] returned from the mod.io API. |

# unsubscribeFromMod

```haxe
unsubscribeFromMod(mod_id:Int, callback:(response:Dynamic)):Void
```

Unsubscribe the authenticated user from the corresponding mod.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id   | `Int` | Mod's unique identifier. |
| callback | `(response:Dynamic)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `Dynamic` | [[Response object]] returned from the mod.io API. |