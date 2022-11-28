Here is a list of known mod for which you need to ban some messages. The given string for each mod need to be put in the config under `misc` ->  `banned_mods_messages` : 
```toml
banned_mods_messages = ["first.ban.item", "second.ban.item"]
```


### [Quark](https://www.curseforge.com/minecraft/mc-mods/quark)
Shared items may be sent twice in chat. You need to ban `vazkii.quark.content.management.module.ItemSharingModule` for the second message to disappear