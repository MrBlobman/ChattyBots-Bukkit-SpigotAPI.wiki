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
