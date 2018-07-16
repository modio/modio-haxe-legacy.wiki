Welcome to the modioHaxe wiki!

These are the functions and classes wrapped so far:

# Initialization and process

## init

```
init(environment:Int, game_id:Int, api_key:String):Void
```

[see SDK documentation](https://github.com/DBolical/modioSDK/wiki/Initialization,-Process-and-Shutdown-(C-compatible)#modioinit)

## process

```
process():Void
```

[see SDK documentation](https://github.com/DBolical/modioSDK/wiki/Initialization,-Process-and-Shutdown-(C-compatible)#modioprocess)

# Authentication

## emailRequest

```
emailRequest(email:String, callback:(response_code:Int, Void)):Void
```

[see SDK documentation](https://github.com/DBolical/modioSDK/wiki/User-Authentication-%28C-compatible%29#modioemailrequest)

## emailExchange

```
emailExchange(security_code:String, callback:(response_code:Int, Void)):Void
```

[see SDK documentation](https://github.com/DBolical/modioSDK/wiki/User-Authentication-%28C-compatible%29#modioemailexchange)

## isLoggedIn

```
isLoggedIn():Bool
```

[See SDK documentation](https://github.com/DBolical/modioSDK/wiki/User-Authentication-%28C-compatible%29#modioisloggedin)

## logout

```
logout(https://github.com/DBolical/modioSDK/wiki/User-Authentication-%28C-compatible%29#modiologout):Bool
```

[See SDK documentation]()

# Mods

## getMods

```
getMods(Int, Int, Int, (Array<Dynamic>, response_code:Int, Void)):Int
```

[See SDK documentation](https://github.com/DBolical/modioSDK/wiki/Mods-%28C-compatible%29#modiogetmods)

## addMod

```
addMod(mod_creator:ModCreator, callback:(response_code:Int, Void)):Int
```

[See SDK documentation](https://github.com/DBolical/modioSDK/wiki/Mods-%28C-compatible%29#modioaddmod)

## editMod

```
editMod(mod_id:Int, mod_editor:ModEditor, callback:(response_code:Int, Void)):Int
```

[See SDK documentation](https://github.com/DBolical/modioSDK/wiki/Mods-%28C-compatible%29#modioeditmod)

# Subscriptions

## subscribeToMod

```
subscribeToMod(mod_id:Int, callback:(response_code:Int, Void)):Void
```

[See SDK documentation](https://github.com/DBolical/modioSDK/wiki/Subscriptions#subscribemod)

## unsubscribeFromMod

```
unsubscribeFromMod(mod_id:Int, callback:(response_code:Int, Void)):Void
```

[See SDK documentation](https://github.com/DBolical/modioSDK/wiki/Subscriptions#unsubscribemod)

# Downloads

## installMod

```
installMod(mod_id:Int):Void
```

[See SDK documentation](https://github.com/DBolical/modioSDK/wiki/Downloads-%28C-compatible%29#modioinstallmod)

## uninstallMod

```
uninstallMod(mod_id:Int):Void
```

[See SDK documentation](https://github.com/DBolical/modioSDK/wiki/Downloads-%28C-compatible%29#modiouninstallmod)

## pauseDownloads

```
pauseDownloads():Void
```

[See SDK documentation](https://github.com/DBolical/modioSDK/wiki/Downloads-%28C-compatible%29#modiopausedownloads)

## resumeDownloads

```
resumeDownloads():Void
```

[See SDK documentation](https://github.com/DBolical/modioSDK/wiki/Downloads-%28C-compatible%29#modioresumedownloads)

## prioritizeDownload

```
prioritizeDownload(mod_id:Int):Void
```

[See SDK documentation](https://github.com/DBolical/modioSDK/wiki/Downloads-%28C-compatible%29#modioprioritizemoddownload)

## setDownloadListener

```
setDownloadListener(callback:(Int, Int, Void)):Void
```

[See SDK documentation](https://github.com/DBolical/modioSDK/wiki/Downloads-%28C-compatible%29#modiosetdownloadlistener)

## getModDownloadQueue

```
getModDownloadQueue():Array<Dynamic>
```

[See SDK documentation](https://github.com/DBolical/modioSDK/wiki/Downloads-%28C-compatible%29#modiogetmoddownloadqueue)

## getInstalledMods

```
getInstalledMods():Array<Dynamic>
```

[See SDK documentation](https://github.com/DBolical/modioSDK/wiki/Downloads-%28C-compatible%29#modiogetinstalledmods)

## getModState

```
getModState(mod_id:Int):Int
```

[See SDK documentation](https://github.com/DBolical/modioSDK/wiki/Downloads-%28C-compatible%29#modiogetmodstate)

# Uploads

## setUploadListener

```
setUploadListener(callback:(Int, Int, Void)):Void
```

[See SDK documentation](https://github.com/DBolical/modioSDK/wiki/Uploads-%28C-compatible%29#modiosetuploadlistener)

## getModfileUploadQueue

```
getModfileUploadQueue():Array<Dynamic>
```

[See SDK documentation](https://github.com/DBolical/modioSDK/wiki/Uploads-%28C-compatible%29#modiogetmodfileuploadqueue)

# Modfiles

## addModfile

```
addModfile(mod_id:Int, modfile_creator:ModfileCreator, callback:(response_code:Int, Void)):Int
```

[See SDK documentation](https://github.com/DBolical/modioSDK/wiki/Modfiles-%28C-compatible%29#modioaddmodfile)

# Me (current user methods)

## getAuthenticatedUser

```
getAuthenticatedUser(Int, Dynamic, Void):Int
```

[See SDK documentation](https://github.com/DBolical/modioSDK/wiki/Me-%28C-compatible%29#modiogetauthenticateduser)