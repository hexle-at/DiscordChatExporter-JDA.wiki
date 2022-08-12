## DiscordChatExporter-JDA
In this wiki, all the important information can be found!

The ChatExporter is made for JDA versions: _5.0.0_ <br>
--> It will work in other versions too, but you need to remove 3 lines when you use it in a version lower than 4.3.0.

We appreciate if you DO NOT modify anything else in the code!!
It would be nice, if you leave the last two div elements in the code too.🙂 

#### Latest Version: N/A yet!
<br>

## How to use
```java
ChatExporter chatExporter = new ChatExporter();
File file = chatExporter.exportChat((TextChannel) channel, message, 100, "FileName.html");

//Or when just having a OffsetDateTime - for example when you want to connect the exporter to a slash command event

File file = chatExporter.exportChat((TextChannel) channel, event.getTimeCreated(), 100, "FileName.html");

```
**channel**= the channel that should be exported<br>
**message**= the command/trigger message<br>
**100** = amount of messages that should be exported (start = newest message)<br>
**FileName** = the name of the export file -> Leave empty to use the inbuilt fileNameSystem !!! Don't forget ``.html`` at the end!!<br> 

You don't want to hang up the complete bot? Just use this version:<br>
```java

private File lastFile;

public void your_Method(TextChannel channel, Message message, int amount, String channelname) {
   new Thread(() -> {
       Thread thread = new Thread(() -> {
           ChatExporter chatExporter = new ChatExporter();
           lastFile = chatExporter.exportChat((TextChannel) channel, message, amount, channelname);
       });
       thread.start();
       try {
           thread.join();
       } catch (InterruptedException ex) {
           ex.printStackTrace();
       }
       channel.sendFile(lastFile).queue();
       //Do something else with the file
   }).start();
}
```

If you want to delete the file at the end:<br>
``lastFile.delete();``


## What is the "Lastest CSS Version"?
When there is a new update concerning the CSS (style), all ChatExports that were exported so far, have the chance to use
the "Latest CSS Version". 

<br>

## You need help, or have any suggestions?

Join our discord: [Hexle](https://dc.hexle.at)
<br>
You can also open an issue if you find any bugs or have recommendations!