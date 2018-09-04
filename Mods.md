# getAllMods

```
getAllMods(filter_type:Int, limit:Int, offset:Int, callback:(mods:Array<Dynamic>, response_code:Int)):Int
```

The following filters types are available so far:
* MODIO_SORT_BY_ID
* MODIO_SORT_BY_RATING
* MODIO_SORT_BY_DATE_LIVE
* MODIO_SORT_BY_DATE_UPDATED

[See SDK documentation](https://github.com/DBolical/modioSDK/wiki/Mods-%28C-compatible%29#modiogetallmods)

# addMod

```
addMod(mod_creator:ModCreator, callback:(response_code:Int)):Int
```

[See SDK documentation](https://github.com/DBolical/modioSDK/wiki/Mods-%28C-compatible%29#modioaddmod)

# editMod

```
editMod(mod_id:Int, mod_editor:ModEditor, callback:(response_code:Int)):Int
```

[See SDK documentation](https://github.com/DBolical/modioSDK/wiki/Mods-%28C-compatible%29#modioeditmod)