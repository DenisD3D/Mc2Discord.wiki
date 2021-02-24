Each discord Server/Channel/Member has an unique id.
Minecraft2Discord use channels ids to identify the channel (or Member) you want to use.
Discord ids isn't something secret like token. Everyone can access it.

There is to way to get a Channel id :

- First option is to enable developper mode : [https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-)
Then you can right click any channel and use the Copy ID button.

- Second option if you don't want to enable developper mode : tag any channel (eg : `#ingame-chat`) and add a backslash `\` in front (`\#ingame-chat`). Send the message. The id of the channel is the number in the middle of your message : ~<#~**777192760355979264**~>~

You can now paste this number in the config.

To get the id of a Member you can :
 - With developper mode enabled : Right click a Member and use the Copy ID button.
 - Without developper mode : tag any member (eg : `@Superman#1234`) and add a backslash `\` in front (`\@Superman#1234`). Send the message. The id of the member is the number in the middle of your message : ~<@~**398486141843800074**~>~