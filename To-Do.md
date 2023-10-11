* New Features:
  * use embedded messages. At the minimum, Message sending class should have a template for errors.
  * role assigning feature
  * movie-review
  * color assignment
  * shell script for dependency installs
* GeorgeChampBot:
  * Announcements are made twice
* Meme Review:
  * move meme_emojis to .env 
  * support for standard emojis
  * mechanism for hiding who sent meme
  * if same vote, person who sent first wins
  * Use classes when appropriate
  * BUG: Changing votes on old memes causes them to be considered in 'Meme of the Week' (even if the old meme was not posted this week).
* Emote Leaderboard:
  * Investigate emote count for standard emotes
  * Automatize !plsdelete and !plstransfer
* Music Bot: 
  * make queueing songs no longer O(n)
  * make volume consistent
  * support multiple voice calls
* Dota Replay:
  * `Hero Id` is not sequential which is causing logic issues