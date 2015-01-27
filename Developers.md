Download the jar from [spigot](spigotLinkOneDay) and the plugin will run on its own with imaginary AIs
that will respond to the questions they are asked in chat.

Add the jar to the build path and add `ChattyBots` as a dependency in your plugin.yml.

###Sample Event Handler
You can listen for a BotAskedQuestionEvent as you would any other event. Make sure to register you listener!
More info on the event can be found on the [Javadocs](http://mrblobman.github.io/ChattyBots-Bukkit-SpigotAPI/io/github/MrBlobman/ChattyBots/BotAskedQuestionEvent.html)
```Java
	@EventHandler
	public void onQuestionAsked(BotAskedQuestionEvent event){
		if (!event.isCanceled() && event.getQuestion().startsWith("!")){
			Bot bot = event.getBotAsked();
			String question = event.getQuestion();
			event.getWhoAsked().sendMessage("You asked "+ChatColor.translateAlternateColorCodes('&',bot.getName())+" "+question);
		}
	}
```

###Asking the bots questions
First obtain a List of `BotEntry`'s using 
```Java
ChattyBots.getInstance().getRegisteredBots()
```
Each `BotEntry` has an associated trigger word (String) and a bot (Bot) that you can get with `getTrigger()` and `getBot()` respectively. Once you have the `Bot` you can easily ask it questions using
```Java
String answer = bot.ask("My question", somePlayerObject);
```
I would recommend running the above asynchronously as it is a web request and inevitably takes some time. But have no fear because chat is also asynchronous! 

The plugin itself will already broadcast the bots response to all online players but this can be canceled and handled yourself with the `BotAskedQuestionEvent`.