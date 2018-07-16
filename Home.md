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
emailRequest(String, (Int, Void)):Void
```

[see SDK documentation](https://github.com/DBolical/modioSDK/wiki/User-Authentication-%28C-compatible%29#modioemailrequest)

## emailExchange

```
emailExchange(String, (Int, Void)):Void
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
getMods(Int, Int, Int, (Array<Dynamic>, Int, Void)):Int
```

[See SDK documentation](https://github.com/DBolical/modioSDK/wiki/Mods-%28C-compatible%29#modiogetmods)

## addMod

```
addMod(ModCreator, (Int, Void)):Int
```

[See SDK documentation](https://github.com/DBolical/modioSDK/wiki/Mods-%28C-compatible%29#modioaddmod)

## editMod

```
editMod(Int, ModEditor, (Int, Void)):Int
```

[See SDK documentation](https://github.com/DBolical/modioSDK/wiki/Mods-%28C-compatible%29#modioeditmod)

# Subscriptions

## subscribeToMod

```
subscribeToMod(Int, (Int, Void)):Void
```

[See SDK documentation](https://github.com/DBolical/modioSDK/wiki/Subscriptions#subscribemod)

## unsubscribeFromMod

```
unsubscribeFromMod(Int, (Int, Void)):Void
```

[See SDK documentation](https://github.com/DBolical/modioSDK/wiki/Subscriptions#unsubscribemod)

# Downloads

## installMod

```
installMod(Int):Void
```

[See SDK documentation](https://github.com/DBolical/modioSDK/wiki/Downloads-%28C-compatible%29#modioinstallmod)

## uninstallMod

```
uninstallMod(Int):Void
```

[See SDK documentation](https://github.com/DBolical/modioSDK/wiki/Downloads-%28C-compatible%29#modiouninstallmod)

## pauseDownloads

```
pauseDownloads():Void
```

[See SDK documentation](https://github.com/DBolical/modioSDK/wiki/Downloads-%28C-compatible%29#modiopausedownloads)

## resumeDownloads

```
resumeDownloads(Void):Void
```

[See SDK documentation](https://github.com/DBolical/modioSDK/wiki/Downloads-%28C-compatible%29#modioresumedownloads)

## prioritizeDownload

```
prioritizeDownload(Int):Void
```

[See SDK documentation](https://github.com/DBolical/modioSDK/wiki/Downloads-%28C-compatible%29#modioprioritizemoddownload)

## setDownloadListener

```
setDownloadListener((Int, Int, Void)):Void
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
getModState(Int):Int
```

[See SDK documentation](https://github.com/DBolical/modioSDK/wiki/Downloads-%28C-compatible%29#modiogetmodstate)

# Uploads

## setUploadListener

```
setUploadListener((Int, Int, Void)):Void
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
addModfile(Int, ModfileCreator, (Int, Void)):Int
```

[See SDK documentation](https://github.com/DBolical/modioSDK/wiki/Modfiles-%28C-compatible%29#modioaddmodfile)

# Me (current user methods)

## getAuthenticatedUser

```
getAuthenticatedUser(Int, Dynamic, Void):Int
```

[See SDK documentation](https://github.com/DBolical/modioSDK/wiki/Me-%28C-compatible%29#modiogetauthenticateduser)