* move meme_emojis to .env, allow us to use standard emojis as well custom emojis for meme review
* emote count for standard emotes is broken. remove need for !plsdelete and !plstransfer
* use embedded messages. At the minimum, Message sending class should have a template for errors.
* role assigning feature
* shell script for dependency installs
* Music Bot stretch goals: 
  * make queueing songs no longer O(n)
  * make volume consistent
  * Current time indicator doesn't account for pauses (ffmpeg might help)
  * support multiple voice calls
* BUG - `Hero Id` is not sequential which is causing logic issues
* BUG - _Weekly emote update_ and _Memer of the Week_ are calculated twice back to back