Pickup Basketball Poll Bot
A small Python bot that posts a daily “Who’s going to the park for pickup basketball?” poll in a Discord channel, tracks reactions, and summarizes who’s in for the run.

Features
Posts an automatic daily poll at a configured time (e.g., 3:00 PM).

Lets people respond with reactions:

✅ = in

❌ = out

🤷 = maybe

Tracks who reacted ✅ and summarizes how many players are in (with mentions).

Optional manual !pickup command to trigger a poll on demand.

Requirements
Python 3.9+ (recommended).

A Discord account and server where you can add a bot.

A Discord bot token from the Developer Portal.

Python dependencies:

bash
pip install discord.py
Configuration
In the script, configure the following constants near the top:

python
BOT_TOKEN = os.getenv("DISCORD_BOT_TOKEN")  # or paste your token here
TARGET_CHANNEL_ID = 123456789012345678      # replace with your channel ID
POLL_TIME_24H = time(hour=15, minute=0)     # time to post poll (24h format)
MIN_PLAYERS = 4                             # minimum players to say "run is on"
POLL_DURATION_MIN = 90                      # poll open duration in minutes
Steps to configure:

Bot token

Create a bot in the Discord Developer Portal and copy the token.

Either set DISCORD_BOT_TOKEN as an environment variable or hardcode it in BOT_TOKEN.

Channel ID

Enable Developer Mode in Discord settings.

Right-click the target text channel → “Copy ID” and paste into TARGET_CHANNEL_ID.

Schedule and thresholds

Change POLL_TIME_24H to your preferred daily time.

Adjust MIN_PLAYERS to however many players you need for a good run.

Adjust POLL_DURATION_MIN for how long you want the poll to stay open.

How it works
Scheduling
The bot uses discord.ext.tasks to run a loop every 24 hours and sleep until the configured daily time. When the time is reached, it:

Sends the poll message to the configured channel.

Adds the ✅, ❌, and 🤷 reactions to the message automatically.

Waits POLL_DURATION_MIN minutes before summarizing.

Tracking reactions
The bot listens to on_raw_reaction_add and on_raw_reaction_remove events.

It only tracks ✅ reactions as “in,” storing the user IDs in a players_in set.

Adding ✅ adds the user to the set; removing ✅ removes them.

Summary
After the poll duration:

The bot counts the number of players in players_in.

If num_players >= MIN_PLAYERS, it posts a message saying the run is on and mentions the players.

Otherwise, it posts a message saying there are not enough players.

Usage
Run the bot:

bash
python bot.py
Once running:

Every day at POLL_TIME_24H, a poll message will appear in the configured channel.

Members react with ✅, ❌, or 🤷 to indicate their status.

After the configured duration, the bot posts a summary.

Optional manual poll:

Type !pickup in any channel where the bot has access.

The bot will send a manual poll message and add the same reactions.
