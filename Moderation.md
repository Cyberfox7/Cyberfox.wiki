This is a guide for how to moderate a server using **Cyberfox**.<br />
# 📖 Introduction<br />

Cyberfox has all the tools that you need to moderate effectively and efficiently. The first thing you'll want to do is check out what prefix Cyberfox is using on your server. <br />
(By Default, the prefix is: `.`). <br /><br />

To see if Cyberfox is using any additional prefixes, simply use: `.settings`.<br />
**NOTE: YOU MUST have Manage Server permissions** or above, otherwise speak with your Moderator/Admin or Server Owner.<br />
Also check out the [Moderation Commands section in the Full Command Reference](https://github.com/Cyberfox7/Cyberfox/wiki/Commands#-moderation-commands)



# 📋 Moderation Commands
### Kicking, Banning, Softbanning, Muting<br />
All of these commands are pretty simple. The arguments for each is `.commandName <@users> [time] [reason]`.<br /> 
All of these can be used on multiple users at once, and supports userIDs instead of mentions if you prefer. Both banning and muting support `[time]` input, and users will automatically be unbanned or unmuted after the given amount of time has elapsed.  (kicking and softbanning _**DO NOT**_ support times).<br /> 
The `[reason]` is optional but highly recommended as it will be used in both Discord's Audit Log as well as Cyberfox's Moderation Log, if Moderation Log is set.<br />
## Examples:
```
.kick @Yerda#9099 @Yermaw#6066 @JackiesWeeBoi#9909 @Jackie#6606 emoji spamming
.mute @AshKetchup#0666 @Red#0999 25 min Arguing with moderator action and Attempting to use a bike indoors.
.softban 600930618234107306
.ban 007313079788641341 @ClydeBot#0001
```


### Clearing Messages<br />
Cyberfox's `.clear` command deletes between 2 and 1000 messages and supports many options and filters.<br />
Check out the full command reference page on [Clearing Messages](https://github.com/Cyberfox7/Cyberfox/wiki/Clearing-Messages) for more information of this feature.


### Strike Management and Setup<br />
Strike is a point system for dealing with bad behaviour. It can easily be setup by using the `.punishment` command.<br />
Check out the full command reference page on [Strikes](https://github.com/Cyberfox7/Cyberfox/wiki/Strikes) for more information of this feature.


### Using Slowmode<br />
With Cyberfox- Moderators can set Discord's slowmode to values that aren't available within Dabstacord. Moderators can also temporarily enable slowmode and let Cyberfox automagically turn it back off after the given amount of time. To enable slowmode, use `.slowmode <time>`, where `<time>` is the delay between messages. For example, `.slowmode 1s` enables 1-second slowmode, which normally isn't possible within discord. To enable slowmode temporarily, include a brace (`|`) and an additional duration. For example, to enable 1-second slowmode for the next hour, you'd use `.slowmode 1s | 1h`.



# 📘 Moderation Log<br />
The moderation log is a channel that keeps track of all moderator actions taken within the server. This log will track bans, unbans, softbans, timed bans, mutes, unmutes, timed mutes, kicks, cleaned messages, changes to the raid mode setting, and strikes, even if you don't use Cyberfox to perform the actions. When possible, make sure to provide reasons for all actions to keep the server organized. To set up a log channel, simple do `.setup modelog channelName`. Check out [Commands Page](https://github.com/Cyberfox7/Cyberfox/wiki/Commands#-moderation-commands) for more details


# 📝 Reasons<br />
When banning or kicking someone with Discord, you're given a box in which to type a reason. Additionally, Cyberfox's commands support the reasons for the actions that you may perform with them. However, sometimes you might not have time to write out a reason, or simply forget to do so, and when the action is logged, it says <br /> 
`[no reason specified]`. Don't worry, You can update this reason with the `.reason` command!<br /><br />

## Usage:
```
.reason [case number] <reason>
```
You can find the case number after the timestamp in the moderation log. If you don't provide a case number, Cyberfox will look for the most recent case that doesn't have a reason.<br />


## Examples:
```
.reason 21 Playing Fortnite
.reason NoT In mY ChRisTiAn SeRvEr
```