You are a modder and you would like to send more message to discord ? This page is for you ! Using forge InterModCommunication (IMC) you can send message like advancement to discord without complication.

To send a message just use :
`InterModComms.sendTo("minecraft2discord", "discord_channel", () -> "message_content");`
> Replace `discord_channel` with :
> * chat_channel to send the message in the channel specified for chat messages in the config file.
> * info_channel to send the message in the channel specified for every other messages in the config file.
> * A custom channel id (need to be digits only) to send the message in a specific channel.

> Replace `message_content` with the content of your message.