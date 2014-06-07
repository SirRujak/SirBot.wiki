# HOW TO USE

Within the source file open SirBot.py with any text editor(Python ships with its own editor if you are having troubles) and edit the three functions checkChatCommand, checkChatStandard, and checkChatWelcome with checks and responses for any command you want the bot to answer. The format for commands is as follows:

`elif( chatData=="COMMAND_MESSAGE"):`
	`message = "MESSAGE_FOR_BOT_TO_SEND"`

Timers have not been fully implemented yet so all information sent by the bot must be triggered by a command. Commands in the checkChatCommand function can be used by any moderator or the channel owner while checkChatStandard can be used by any viewer.