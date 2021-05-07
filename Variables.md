With Minecraft2Discord you can use some variable to make messages adapte to the context.
Eg : If you want the name of the player to be displayed in the join message you will use the ${player_name} variable. When the message is sent it will be replaced by the name of the player (`${player_display_name} joined the game` become `Superman joined the game`).
The variables are grouped. It is specified above the field wich group are available inside.

The following table list all the available variables :
 
| **Variable** | **Description** |
| --- | --- |
| **Global variables** |  |
| - `${online_players}` | The number of player currently connected to the server |
| - `${max_players}` | The number of slots on the server |
| - `${unique_players}` | The number of unique players who have joined the server |
| - `${motd}` | The motd of the server |
| - `${mc_version}` | The Minecraft version of the server |
| - `${server_hostname}` | The hostname of the server |
| - `${server_port}` | The port of the server |
| - `${now!FORMAT}` | The current datetime with `FORMAT` a valid date time format eg : `yyyy/MM/dd HH:mm:ss` |
| - `${uptime@FORMAT}` | The time elapsed since the server started with `FORMAT` a valid date time format eg : `HH:mm:ss` |
| **Player variables** |  |
| - `${player_name}` | The player account name |
| - `${player_display_name}` | The player name displayed ingame (with preffix, suffix, team, ...) |
| - `${player_uuid}` | The player uuid (usefull for the avatar api) |
| **Advancement variables** |  |
| - `${advancement_title}` | The title of the advancement |
| - `${advancement_description}` | The description of the advancement |
| - `${advancement_display_text}` | The advancement display text |
| - `${advancement_path}` | The minecraft internal advancement name |

Still in writing, more comming soon