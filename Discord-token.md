A token is like the password of an discord account but for bot. With this key your bot can login on discord. **You should never share it**. Someone that have it can do whatever he want we the account of your bot (ban member, ping everyone...). The `/minecraft2discord upload` command remove it from the config before (replaced by VALID, INVALID or EMPTY).

# 1 : Create a new application
<img src="https://user-images.githubusercontent.com/35769613/64487663-32ddb100-d235-11e9-933a-54e441b8427f.png" width="950">
First step to create your new BaseBot you need to go on <a href="https://discordapp.com/developers/applications/">discord developers website</a> <b>1</b> and create a new application <b>2</b>.

# 2 : Name your Bot
<img src="https://user-images.githubusercontent.com/35769613/64487664-32ddb100-d235-11e9-9f58-e401cbbce516.png" width="950">
Second step is to name your application <b>3</b>. This name will be the display name of your bot but you can modify it later.

# 3 : Define your Bot Profile Picture
<img src="https://user-images.githubusercontent.com/35769613/64487665-33764780-d235-11e9-92e4-b82992cdd31b.png" width="950">
This  step is optional. You can define your bot profile picture <b>4</b>. It will be displayed eveywhere your bot is, so choose a good one but you can change of course change it later.

# 4 : Create a Bot account
<img src="https://user-images.githubusercontent.com/35769613/64487667-33764780-d235-11e9-9d11-1c89bc9c04eb.png" width="950">
You have created an application but you haven't any user account for your bot. You need one to make your bot interact with chat or appear in list. Go under "Bot" <b>5</b> and then "Add Bot" <b>6</b>

# 5 : Bot visibility
<img src="https://user-images.githubusercontent.com/35769613/64487662-32ddb100-d235-11e9-8f7e-ce51da633cbd.png" width="950">
In this page, the "Public bot" boolean <b>7</b> define who can invite your bot to his guild. If checked (default) only you can add the bot to a new guild. It's a great option if you wan't a custom bot for your server but not if you project to have your bot in thousand of server.


# 6 : Get the token
<img src="https://user-images.githubusercontent.com/35769613/108604217-d4ff4380-73ac-11eb-9e0a-c7da02da980d.png" width="950">
Congratulation you have successfully created your bot. You can now copy your bot token in the token field in the config. If one day you leak your token, you can always regenerate it with the `Regenerate` button. It will invalidate the previous one.

# 7 : Invite your bot
The way to invite discord bot on a server is a bit different than a classic discord account. Minecraft2Discord provide an easy way to do it.
First restart the Discord bot with `/minecraft2discord restart` it will reload the configuration file.
Then execute the `/minecraft2discord invite` command and open the link. It is set to give your bot only the required permission (Your bot need will not be Administrator but will have some permission like Managing webhook that is used to send chat message)  