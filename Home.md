## DiscordChatExporter-JDA
In this wiki, all the important information can be found!

The ChatExporter is made for JDA versions: _5.0.0_ <br>
--> It will work in other versions too, but you need to remove 3 lines when you use it in a version lower than 4.3.0.

We appreciate if you DO NOT modify anything else in the code!!
It would be nice, if you leave the last two div elements in the code too.🙂 

#### Latest Version: N/A yet!
<br>

## How to use
`ChatExporter chatExporter = new ChatExporter();`<br>
`File file = chatExporter.exportChat((TextChannel) channel, message, 100, "FileName", true);` <br>
**channel**= the channel that should be exported<br>
**message**= the command/trigger message<br>
**100** = amount of messages that should be exported (start = newest message)<br>
**FileName** = the name of the export file -> Leave empty to use the inbuilt fileNameSystem<br>
**true**= deleteFileAfterExport (set to false, so it will remain in the directory)<br>

## What is the "Lastest CSS Version"?
When there is a new update concerning the CSS (style), all ChatExports that were exported so far, have the chance to use
the "Latest CSS Version". 

<br>

## You need help, or have any suggestions?

Join our discord: [Hexle](https://dc.hexle.at)
<br>
You can also open an issue if you find any bugs or have recommendations!