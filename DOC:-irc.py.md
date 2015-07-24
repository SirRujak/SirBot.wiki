# Function: Download and install modules/updates.
## Application.py data:
1. send(self.message):

## Class Functions:
1. startup(self, master):
  * Sets network and dispatcher values.
2. tick(self, data):
  * Sets the class instance time to the current time.
  * Checks if enough time has passed. If so calls the instances twitchUsersUpdate() function.
3. idletick(self):
  * UNIMPLEMENTED
4. shutdown(self):
  * UNIMPLEMENTED
5. timeStamp(self):
  * Returns the current time in human readable formatting.
6. send(self.message):
  * Places a list containing a network connection, a list of strings, and the modules name into the working queue.
7. styleChat(self, data):
  * DEPRECIATED \(Possibly implement tag for actions, low priority\)
8. inFormat(self, message, times):
  * message is a value directly served by the chat server.
  * times is the time at which the message was sent.
  * Returns a list as [times, channel, msgID, delimiter, message, extratag]
    * times is the time of the message.
    * channel is the channel the message was sent in.
    * delimiter is either the empty string '' or the string '\: '
    * message is the parsed message.
    * extratag specifies the type of data returned such as Info, Users, Part, Join, Action, and Error
9. inFormatPING(self, message, times):
  * Takes a ping message and formats it into the following list:
    * [times, '', 'Server', '\:', message, \['Ping','Info'\]\]
10. twitchJoin(self, user, channel):
  * Checks to see if the channel is in the users dictionary, if not adds to it. Finally calls self.gropuAdministrator(channel, user)
11. twitchPart(self, user, channel):
  * Removes user from a particular channel and calls twitchUsersUpdate(self, channel=None, data=None).
12. twitchUsersUpdate(self, channel=None, data=None):
  * Updates the user listing for a particular channel.
  * When given a channel it adds the following lists to the outputqueue:
    * \[26, \['users', userlist\]\]
      * userlist is the return of self.sortUsers()
    * \[27, self.users\]
13. sortUsers(self):
  * If the show channels setting is active it will group users and sort them under the channel titles by calling self.groupUsers(self, achannel) where achanel is each channel active. Otherwise sorts all users into one list by calling the self.groupUsers() function.
14. groupUsers(self, achannel=None):
  * Groups the users into their channel sets or all together.
15. orderUsers(self, data):
  * Alphabetizes a list of users taken in as data.
16. groupAdministrator(self, channel, user):
  * Needs finishing. Currently adds the channel owner as an administrator.
17. setUserColor(self, user, color):
  * UNIMPLEMENTED
18. emoteHandler(self, user, emoteslist):
  * UNIMPLEMENTED
19. handleMods(self, channel, user):
  * If a user is a mod in a channel it updates the self.users dictionary to reflect that. Calls twitchUsersUpdate()
20. handleSubscribers(self, user):
  * UNIMPLEMENTED
21. handleStaff(self, user):
  * UNIMPLEMENTED
22. outFormat(self, message):
  * Returns a tuple of self.channels[0] and the message.

### NOTES:
Tags:
  * input/*username*/server/console
  * time/text
Types of messages:
  * join, part, welcome, users, ping, mods, info, error, recovered, raw
Outgoing messages:
  * \['\<timestamp\>','\<channel\>','\<input/*username*/server/console\>','\:','\<message\>',\[\<extra-tags\>\]\]