With Minecraft2Discord you can use some variable to make messages adapte to the context.
Eg : If you want the name of the player to be displayed in the join message you will use the ${player_name} variable. When the message is sent it will be replaced by the name of the player (`${player_display_name} joined the game` become `Superman joined the game`).
The variables are grouped. It is specified above the field wich group are available inside.

The following table list all the available variables :
 
| **Variables** | **Descriptions** |
| --- | --- |
| | |
| **Global variables** |  |
| - `${online_players}` | The number of player currently connected to the server |
| - `${max_players}` | The number of slots on the server |
| - `${unique_players}` | The number of unique players who have joined the server |
| - `${motd}` | The motd of the server |
| - `${mc_version}` | The Minecraft version of the server |
| - `${server_hostname}` | The hostname of the server |
| - `${server_port}` | The port of the server |
| - `${now!FORMAT}` | The current datetime with `FORMAT` a valid date time format eg : `yyyy/MM/dd HH:mm:ss` |
| - `${uptime@FORMAT}` | The time since the server started with `FORMAT` a valid date time format eg : `HH:mm:ss` |
| | |
| **Player variables** |  |
| - `${player_name}` | The player account name |
| - `${player_display_name}` | The player name displayed ingame (with preffix, suffix, team, ...) |
| - `${player_uuid}` | The player uuid (usefull for the avatar api) |
| | |
| **Advancement variables** |  |
| - `${advancement_title}` | The title of the advancement |
| - `${advancement_description}` | The description of the advancement |
| - `${advancement_display_text}` | The advancement display text |
| - `${advancement_path}` | The minecraft internal advancement name |
| | |
| **Death variables** |  |
| - `${death_message}` | The complete death message |
| - `${death_damage_type}` | The type of damage that killed the player (usefull for emoji) |
| - `${death_combat_duration}` | The duration of the combat |
| - `${death_attacker_name}` | The name of the killer (name of a mob or another player) |
| - `${death_attacker_health}` | The amount of health remaining to the killer |
| | |
| **Message variable** |  |
| - `${message}` | The content to send |
| | |
| **Discord member variables** |  |
| - `${member_name}` | The name of the member account |
| - `${member_discriminator}` | The discriminator of the member account (#0000) |
| - `${member_tag}` | The name + the discirminator (AccountName#0000) |
| - `${member_nickname}` | The nickname of the member on the current discord server |
| - `${member_avatar_url}` | The URL of the profile picture of the member |
| | |
| **Logging variables** |  |
| - `${log_logger_name}` | The name of the logger |
| - `${log_thread_name}` | The name of the thread the log is comming from |
| - `${log_time!FORMAT}` | The datetime the log was sent with `FORMAT` a valid date time format eg : `HH:mm:ss` |
| - `${log_level}` | The logging level of the log (INFO, WARN, DEBUG, ...) |
| - `${log_message}` | The message contained in the log |
