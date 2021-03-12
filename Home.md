Welcome to the Minecraft2Discord wiki!


## Getting started guide

a. Download the mod from curseforge and place it in your "mods" folder\
b. Launch your server. It will generate an configuration file located under `/<server_directory>/config/minecraft2discord.toml`\
c. Create a new discord bot. This process is detailed here : https://github.com/DenisD3D/Minecraft2Discord/wiki/Discord-token\
d. In the configuration filen, under the `[General]` category, there is a `token` field. Past the token you got in the previous step between the quotes : token="xxxxxxxxxxxxxxxx"\
e. Then find the `[[Channels.Channel]]` block that is just under. Past the discord channel id of wich you want message to be sent to in the `id` field` (without quotes for an id). If you don't know how to get a discord id, take a look here : https://github.com/DenisD3D/Minecraft2Discord/wiki/Discord-ids\
f. Reload the configuration with the `/minecraft2discord restart` command (or restart the server)\
g. Use the `/minecraft2discord invite` command to get your bot invitation link with only the required permission. Open the link and select the server you want to add your bot on\
h. You can edit the rest of the config file to customize the features as desired. Don't forget to use the `/minecraft2discord restart` after you edited the config\