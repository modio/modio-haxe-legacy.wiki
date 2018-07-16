Welcome to the modioHaxe wiki!

These are the functions and classes wrapped so far:

init(environment:Int, game_id:Int, api_key:String):Void

[SDK](https://github.com/DBolical/modioSDK/wiki/Initialization-and-Shutdown-%28C-compatible%29#initialization)

process():Void
emailRequest(String, (Int, Void)):Void
emailExchange(String, (Int, Void)):Void
isLoggedIn():Bool
logout():Bool
getMods(Int, Int, Int, (Array<Dynamic>, Int, Void)):Int
subscribeToMod(Int, (Int, Void)):Void
unsubscribeFromMod(Int, (Int, Void)):Void
installMod(Int):Void
uninstallMod(Int):Void
pauseDownloads():Void
resumeDownloads(Void):Void
prioritizeDownload(Int):Void
setDownloadListener((Int, Int, Void)):Void
getModDownloadQueue():Array<Dynamic>
setUploadListener((Int, Int, Void)):Void
getModfileUploadQueue():Array<Dynamic>
getInstalledMods():Array<Dynamic>
getModState(Int):Int
addMod:ModCreator((Int, Void)):Int
editMod(Int, ModEditor, (Int, Void)):Int
addModfile(Int, ModfileCreator, (Int, Void)):Int
getAuthenticatedUser(Int, Dynamic, Void):Int