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
  * 