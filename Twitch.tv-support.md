Twitch.tv runs a custom IRC server that doesn't support the full IRC protocol. This has required some tweaks in [**PircBotX 2.1**, see the DevVersion page for how to get it](DevVersion)

First to connect you need an OAuth token as specified here: http://help.twitch.tv/customer/portal/articles/1302780-twitch-irc

The connect section translates to

```
new Configuration.Builder()
	.setAutoNickChange(false) //Twitch doesn't support multiple users
	.setOnJoinWhoEnabled(false) //Twitch doesn't support WHO command
	.setCapEnabled(true)
	.addCapHandler(new EnableCapHandler("twitch.tv/membership")) //Twitch by default doesn't send JOIN, PART, and NAMES unless you request it, see https://github.com/justintv/Twitch-API/blob/master/IRC.md#membership

	.addServer("irc.twitch.tv")
	.setName("MyTwitchUsername") //Your twitch.tv username
	.setServerPassword("oauth:bigAlphanumericString") //Your oauth password from http://twitchapps.com/tmi
	.addAutoJoinChannel("#vgbootcamp") //Some twitch channel

	.addListener(new MyListener())
	//The rest of your config...
```

Note: Recently Twitch implemented `CAP LS` so `setCapEnabled(false)` is no longer necessary. 

Optionally you can enable IRCv3 Message Tags as defined here ( https://github.com/justintv/Twitch-API/blob/master/IRC.md#tags ) for more information about the user with:

```
.addCapHandler(new EnableCapHandler("twitch.tv/tags"))
```

The tag data is available in MessageEvent.getTags()