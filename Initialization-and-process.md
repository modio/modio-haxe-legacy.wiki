# init

```haxe
init(environment:Int, game_id:Int, api_key:String):Void
```

SDK documentation: [modioInit](https://github.com/DBolical/modioSDK/wiki/Initialization,-Process-and-Shutdown-(C-compatible)#modioinit)

API documentation: [Authentication](https://docs.mod.io/#authentication)

Initializes mod.io SDK on your project to access API functionality. This will setup a `.modio/` directory as mod.io working directory in your project's path.

| Name | Type | Description |
| ---- | ---- | ----------- |
| environment | `u32` | Server [[Environment]]. |
| game_id     | `u32` | Your game unique identifier. |
| api_key     | const std::string& | Your game unique API key, grab this from the [mod.io](https://mod.io/apikey) website. |

# process

```haxe
process():Void
```

SDK documentation: [modioProcess](https://github.com/DBolical/modioSDK/wiki/Initialization,-Process-and-Shutdown-(C-compatible)#modioprocess)

API documentation: n/a

This function handles transfers and callbacks in an non-blocking way. We recommend calling it regularly when performance is not critical, for example in menus or modding tools. Be mindful this function may impact the frame rate and online latency, we recommend not calling it in-game or better yet you could let your players decide.