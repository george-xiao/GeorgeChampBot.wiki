#### GeorgeChampBot:
* Standardize messages. Colors, images, etc. Use embedded messages. At the minimum, Message sending class should have a template for errors.
* Add a pre-commit hook for linters/formatters. This will force devs to mainitain code quality before merging code. `.vscode/settings.json` references some linters we can use
* Create class for logging. Georgechamp bot should write application logs for debugging in a local file. Stretch goal is to print in a #log channel. Log should have timestamp, filename, line number, component name, and log message.
* Shell script for dependency installs.
#### New Features:
* Role assigning feature
* Movie vote workflow
* [Logging debug information](https://discordpy.readthedocs.io/en/stable/logging.html)
#### Meme Review:
* Features:
  * Mechanism for hiding who sent meme
  * Deprecate meme-review channel
* Bugs:
  * If same vote, person who sent first wins
  * Changing votes on old memes causes them to be considered in 'Meme of the Week' (even if the old meme was not posted this week).
* Nits:
  * Move meme_emojis to .env 
  * Support for standard emojis
  * Refactor to use classes
#### Emote Leaderboard:
* Features:
  * Enable emote count for standard emotes
* Bugs: 
  * Multiple page in leaderboard doesn't work
#### Music Bot:
* Bugs: 
  * Performance issues when queueing multiple songs
* Nits: 
  * Make queueing songs no longer O(n)
#### Dota Replay:
* Features:
  * Notification should tell us if player won
* Bugs: 
  * `Hero Id` is not sequential which is causing logic issues
  * Bot misses games
#### Movie Night:
* Features: 
  * Notify channel if movie night date is updated
  * Send a daily reminder to DatabaseOwner until he acknowledges updating Google Sheets
* Bugs: 
  * Rename `reset-hosts` to `remove-hosts` to go with current convention
* Nits: 
  * Handle event creation. if event doesn't exist, create one. If multiple Movie Night event exists, keep the newest one.
  * Send a second movie night alert closer to start time