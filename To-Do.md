* New Features:
  * Role assigning feature
  * Movie vote workflow
* GeorgeChampBot:
  * Feature: Use embedded messages. At the minimum, Message sending class should have a template for errors.
    * sdf
  * Feature: Color standard for embedded messages.
  * Feature: Shell script for dependency installs
* Meme Review:
  * Feature: mechanism for hiding who sent meme
  * Feature: Deprecate meme-review channel
  * Refactor to use classes
  * Bug: If same vote, person who sent first wins
  * Bug: Changing votes on old memes causes them to be considered in 'Meme of the Week' (even if the old meme was not posted this week).
  * Nit: move meme_emojis to .env 
  * Nit: support for standard emojis
* Emote Leaderboard:
  * Feature: Enable emote count for standard emotes
  * Bug: Multiple page in leaderboard doesn't work
* Music Bot:
  * Bug: Performance issues when queueing multiple songs
  * Nit: make queueing songs no longer O(n)
* Dota Replay:
  * Bug: `Hero Id` is not sequential which is causing logic issues
  * Bug: bot misses games
* Movie Night:
  * Feature: Notify channel if movie night date is updated
  * Bug: Rename `reset-hosts` to `remove-hosts` to go with current convention
  * Nit: Handle event creation. if event doesn't exist, create one. If multiple Movie Night event exists, keep the newest one.