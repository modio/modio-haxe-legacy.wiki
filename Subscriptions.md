# subscribeToMod

```haxe
subscribeToMod(mod_id:Int, callback:(response:Dynamic)):Void
```

Subscribe the authenticated user to a corresponding mod.

**SDK documentation:** [modioSubscribeToMod](https://github.com/DBolical/modioSDK/wiki/Subscriptions-%28C-compatible%29#modiosubscribetomod)

**API documentation:** [Subscribe To Mod](https://docs.mod.io/#subscribe-to-mod)

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id   | `Int` | Mod's unique identifier. |
| callback | `(response:Dynamic)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `Dynamic` | [[Response object]] |

# unsubscribeFromMod

```haxe
unsubscribeFromMod(mod_id:Int, callback:(response:Dynamic)):Void
```

Unsubscribe the authenticated user from the corresponding mod.

**SDK documentation:** [modioUnsubscribeFromMod](https://github.com/DBolical/modioSDK/wiki/Subscriptions-%28C-compatible%29#modiounsubscribefrommod)

**API documentation:** [Unsubscribe From Mod](https://docs.mod.io/#unsubscribe-from-mod)

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id   | `Int` | Mod's unique identifier. |
| callback | `(response:Dynamic)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `Dynamic` | [[Response object]] |