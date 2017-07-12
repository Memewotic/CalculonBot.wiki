Music Commands (EVERY SINGLE COMMAND STARTS WITH M!)

m!help [command]

Give you regular commands and links you to this page for the music commands

Arguments:

[command] A command to print more info on. m!play <song link>

m!play <song text to search for>

Add a song to the queue, or add the first youtube result for the provided search text.

Arguments:

A link to some song. Links are not limited to youtube, see this FAQ entry. Example: m!play https://www.youtube.com/watch?v=gbv-yqqmLH0 or... Some search query you want the bot to look up on youtube. Example: m!play I ran seagulls will play I Ran by A Flock of Seagulls. m!queue

Prints the bot's current queue in chat.

m!np

Prints the currently playing song in the chat.

m!skip

Vote to skip the current song, or if you're the owner, skip the current song.

Skip settings may vary, but the two conditions are either a static number of votes required, or a percent of undefeaned users in voice chat. These values are set by the owner, and the bot will announce how many votes are required to skip when the command is used. As previously stated, the owner can skip at any time.

m!search [service] [number] <query>

Interactively search for a video to add to the queue. The bot will look up number videos and prompts the user to accept or deny each video. This command times out after 30 seconds, and has a hard limit of 10 max search items.

Arguments:

[service] Optionally specify a service to search for videos on. The default is youtube, but it can be any of the following (the short ones are abbreviations): youtube, soundcloud, yahoo, or yt, sc, yh if you don't want to type the whole thing. [number] Optionally specify a number of video results to prompt. The default is 3 and is limited to 10, althought this may be increased in the future. m!shuffle

Shuffles the queue.

m!clear

Clears the queue.

m!pause

Pauses the playback of the current song.

m!resume

Resumes playback of a paused song.

Arguments:
