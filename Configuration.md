#Configuration
###Default Configuration File
```LookML
#Uses a botID of CLEVERBOT for cleverbot
#                JABBERWACKY for jabberwacky
#Otherwise use the bot id from the url of any bot on http://www.pandorabots.com/botmaster/en/mostactive
Bots:
#My personal favourite
  Yala: 8a59af352e346164
#Good responses but slower than other 3
  CleverBot: CLEVERBOT
  JabberWacky: JABBERWACKY
  Chomsky: b0dafd24ee35a477
Yala:
#What words trigger a response from the bot
  TriggerWord: 'Yala'
#What format should the response be displayed in
#<botName> is replaced with the bots name (the use of this variable allows other plugin to modify the name)
#<msg> is replaced with the bots response
#<player> is replaced with the name of the player who asked the bot a question
  MessageFormat: '&8[&b<botName>&8] &e<msg>'
CleverBot:
  TriggerWord: 'CleverBot'
  MessageFormat: '&8[&a<botName>&8] &e<msg>'
JabberWacky:
  TriggerWord: 'JabberWacky'
  MessageFormat: '&8[&aJabberWacky&8] &e<msg>'
Chomsky:
  TriggerWord: 'Chomsky'
  MessageFormat: '&8[&aChomsky&8] &e<msg>'
```

###Keys Explained
|Key | Description|
|------------ | -------------|
|`Bots` | Define all bots. In the form `InternalName: BotId`<br>[CleverBot](http://www.cleverbot.com/) uses a universal BotId of `CLEVERBOT`<br>[JabberWacky](http://www.jabberwacky.com/) uses a universal BotId of `JABBERWACKY`<br>All [PandoraBots](http://www.pandorabots.com/botmaster/en/mostactive) take their id (it is the code at the end of a bots url)|
|InternalName| Has two options that are both REQUIRED. `TriggerWord` and `MessageFormat`<br>`TriggerWord` is the word players much match (CaSeSensITiVe) in their chat message to invoke a response from this bot.<br>`MessageFormat` is the format of this bots response that works with all formatting codes.<ul>`<botName>` is replaced with the name of the bot. Allows for dynamic naming if other plugins so choose.</ul><ul>`<msg>` is replaced with the bots raw response.<ul></ul>`<player>` is replaced with the name of the player who invoked a response.</ul>|