##Here is a list of all available commands:  
#####(Applies to *Nano* version **2.2.4**)
--

**[] = mandatory, () = optional**  
FYI: (owner) means that only I as the author can use that command  
####1. Help commands  
`!help` - helps you get familiar with the bot  
`!help simple`- just some of the smaller/simpler commands  
`!help [command]` - displays description of a command  
  
`!notifydev [message]` - if you find a bug or exploit, please use this or join 'Nano lounge'  
`!suggest [message]` - an alternative for !notifydev, when you have a suggestion  
**If you need assistance, it's much better that you join the help server ;)**  

####2. Conversation 
All of these 'commands' apply to `@Nano` mentions:  
`how are you,`  
`hi,`  
`hey,`  
`do you wanna build a snowman,`  
`ayy,`  
`rip,`  
`do you have a master`  
`what is this,`  
`do you ever get tired,`  
*etc...*  
  
`@Nano prefix` - will tell you what prefix is used (alias: `nano.prefix`)  

####3. Useful Commands  
`!hello (mention)` - Welcomes a **mentioned** person, or if no mentions are present, you.   
`!wiki/!define [term]` - returns a summary of a term from Wikipedia  
`!urban [term]` - returns a summary of a term from Urban dictionary  
`!avatar (mention or name)` - posts a link to your or mentioned person's avatar  
`!uptime` - time since startup  
`!nano` - just some info (alias: `nano.info`)  
`!github` - gives you a link to the Nano repo on GitHub  
`!vote number` - designed for you to vote on a choice when a vote has been started (admins, see `!vote start`)  
  
`!roll number`/`!rng number` - rolls a number from 0 to <number>  
`!dice` - just like roll, but 1 to 6  
`!decide something|something else` - decides between multiple words  
`!8ball [question|question...]` - "answers" your question in an 8ball-way.  
`!randomgif` - sends a random gif from Giphy  
`!quote` - returns a random quote to help you lighten up your day :P  
`!say [something]` - says 
  
`!stats` - stats (alias: `nano.stats`)  
`!status` - even more stats (alias: `nano.status`)  
`!bug` - when you find a bug (alias: `nano.bug`)  
`nano.prefix` - helps you find out the prefix  
  
####4. Steam commands  
`!steam user [community_url]` - Searches for the specified steam id and displays basic info  
`!steam friends [community_url]` - Searches for all friends that the user has  
`!steam games [community_url]` - Searches for all owned games in user's account (including free ones)  
  
####5. Minecraft commands  
`!mc [item_name]` - Searches for items and displays their details  
`!mc [item_id:meta]` - Works the same way, just with ids and meta  
Alias: `!minecraft`  
*FYI:* Items have also been grouped (for example, searching for 'wool' displays all colours of wool)  

####6. TF2 commands  
`!tf [item_name]` - Searches for item prices on backpack.tf  
  
####7. IMDB commands  
`!imdb search [name or title]` - Searches for info on imdb.com  
`!imdb plot [title]` - Displays more detailed storyline  
`!imdb rating [title]` - Displays user and Metascore ratings  
`!imdb trailer [title]` - Gives you a link to the imdb.com trailer  
  
####8. Reminder/Timer commands  
`!remind me in [sometime]: [message]` - sets a timer (sends the message to your dm)  
`!remind here in [sometime]: [message]` - sets a timer (sends the message to the current channel)  
`!remind list` - displays ongoing timers  
`!remind remove [message or time in seconds OR all]` - removes the timer with supplied description (or all timers)  
`!remind` - help message
  
**Time input examples:** `1h 3min 25s`, `2d 3min`, `6h 2s`, etc...  
Please do not use plural keywords (such as _mins_, _hrs_, ...).  
  
####9. Osu! commands  
`!osu [username]` - displays stats about the user from osu!  
  
####10. Cards For Humanity  
`!cfh` - generates a "friend" lobby for Cards For Humanity  

####11. Admin commands  
`!welcomemsg [content]` - Sets the message sent when a member joins the server  
`!banmsg [content]` - Sets the message sent when a member is banned  
`!kickmsg [content]` - Sets the message sent when a member is kicked  
`!leavemsg [content]` - Sets the message sent when a member leaves the server  
For above commands, this formatting applies: ':user:' evaluates to user name (and @user in welcome msg); ':server' equals server name (welcome msg)  
  
`!nuke [amount]`- deletes the last x messages  
`!ping` - checks if the bot is working  
`!kick [mention or name]` - kicks the person  
`!ban [mention or name]` - bans the person  
`!softban [time] [@mention]` - temporarily bans the member  
`!unban [mention or name]` - unbans the person  
`!vote start ["name bla bla" option1|option2|option3...]` - starts a vote  
`!vote end` - ends an ongoing vote and displays the results  
`!playing [status]` - changes the status message (**owner**)  
`!members` - lists all members on the server (WARNING: do not use on big servers, the list will be too long!)  
`!user (mention or name)` - displays info about the user or you  
`!role [add/remove/replacewith] [rolename] [mention]` - does things with roles  
`!cmd add [trigger]|[response]` - adds custom commands  
`!cmd remove ![trigger]` - removes the command  
`!cmd list` - returns a list of all custom commands  
  
`!mute [@mention]`- mutes the mentioned person (deletes all future messages)  
`!unmute [@mention]` - unmutes the mentioned person  
`!mute list` - displays a list of all muted members  
  
`!getstarted` - Helps you set up Nano on your server (available to server owners and people with role named "Nano Admin")
  
`nano.sleep/wake` - hibernates/wakes the bot (only on that server, available to admins)  
`nano.reload` - reloads configuration (**owner**)    
`nano.server.setup` - generates a server file  
`nano.settings [keyword] [True/False]` - manages server settings  (keywords: wordfilter, spamfilter, invitefilter)  
`nano.blacklist [add/remove/list] [channelname]` - blacklists a channel  
`nano.displaysettings` - displays current server settings  
`nano.admins add/remove [mention]` - adds/removes a person from server admins (meaning that they can use admin commands)  
`nano.admins list` - lists current admins  
`nano.invite` - sends you an OAuth2 link to invite the bot to your server (must be the owner) (alias: `!invite`)  
`nano.leaveserver` - leaves the current server  
  
####12. Funny/"meme" commands  
`!cat` - because cats are cute  
`!kappa` - kappa  
`!johncena` - yes. the John Cena meme  
`!rip person` - rest in peperoni indeed  
`ayy lmao` - even more ayy lmao  