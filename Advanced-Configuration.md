
## Advanced configuration
Configuratiion file location: `/<server_directory>/config/mc2discord.toml`
After editing: `/mc2discord restart` to apply the change

### Use Minecraft commands on discord
Mc2Discord allow usage of all Minercaft commands from discord. You must configure permissions before using them.
In the configuration file, find the `[Commands]` section. Each `[[Commands.Command]]` block set the permission if one discord member or role. You can duplicate the whole block to add a new permission. For each block, set `id` to the discord id of the member or of the role you want to assign the permission to ([How to get a discord ID](https://github.com/DenisD3D/Mc2Discord/wiki/Discord-ids)). Then, you can list the command you want to give access in `commands` and/or give a Minecraft permission level. Eg:
```toml
[Commands]
    [[Commands.Command]]
        id = 123456789123456789
        commands = ["help", "list", "weather clear"]
        permission_level = 1
        comment = "Give to Member role permission to use all basic command + /help + /list + /weather clear"
    
    [[Commands.Command]]
        id = 398486141843800074
        commands = []
        permission_level = 4
        comment = "Give permission to DenisD3D to use all OP commands"
```

### Add a logs channel
With Mc2Discord you can forward server logs to a discord channel (except in 1.12.2). You need to decalre a new channel that subscribe to `log` message type. You may also want to have access to command in that channel by subscribing to `command`. Eg: (Don't forget to replace `id` by your own channel ID)
```toml
[[Channels.Channel]]
    id = 123456789123456789
    subscriptions = ["log", "command"]
    mode = "WEBHOOK"
```

### Enable account linking
With account linking you can know which discord account belong to which player, give/require role on Discord for player, whitelist server to member on your Discord. To enable account linking set `account_linking` to `true` under the `[Features]` section. Then, reload the config with `/mc2discord restart` to generate the new part of the config. You should now have the `[Account]` section. Set guild_id to your Discord server ID ([How to get a discord ID](https://github.com/DenisD3D/Mc2Discord/wiki/Discord-ids)). You also need to enable the SERVER_MEMBERS_INTENT on your Discord bot page for all features to work properly ([How to enable the SERVER_MEMBERS_INTENT](https://github.com/DenisD3D/Mc2Discord/wiki/Create-a-Discord-Bot#4-configure-the-bot)). Eg: (Don't forget to replace with your own IDs)
```toml
[Account]
    guild_id = 560085454704214051
    force_link = true  # true or false
    
    [[Account.Policy]]
        required_roles_id = [566633577362620446]  # require this role to link account (eg: Rules Accepted role)
        roles_id_to_give = [560085616315072512]   # this role will be given to linked players (eg: Player role)
```

### Add colors to chat messages from Discord
You can add colors to chat messages from Discord by changing `minecraft_chat_format` under the `[Style]` section. Use `${color_start_XXXX}` and `${color_end}` tags to set colors. Replace XXXX with an hex color (eg: red = #FF0000) or `top_role` for the discord highest role color. Eg:
```toml
[Style]
    minecraft_chat_format = "${color_start_#ffff00}<Discord - ${color_end}${color_start_top_role}${member_nickname}${color_end}${color_start_#ffff00}>${color_end} ${message}"
```
![Chat color](https://user-images.githubusercontent.com/35769613/179735685-e4925aee-d2eb-4e81-9e82-e651b25e864c.png)