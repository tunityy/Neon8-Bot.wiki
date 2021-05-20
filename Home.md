Welcome to the Neon8-Bot wiki! This wiki is under construction.

_Formatting for this page high-key inspired by/ripped off from **[GAwesomeBot.](https://github.com/GAwesomeBot/bot/wiki/Commands)**_
&nbsp;
## Introduction
_**Neon8**_ is a discord bot in development that's handy for playing Vampire: the Masquerade Fifth Edition.

- Roll dice using V5 rules!
- Save your stats for easy look-up!
- Use your saved hunger stat for your rolls!
- Write notes to remember important (or silly) information for the campaign!
- Peacocks? :peacock: _Peacocks!_

More features, including getting more out of saved stats, to make your life easier are Coming Soon:tm:

# Commands

- This bot uses a period < `.` > as the command prefix. In future I may make this assignable by server, but no promises. Because the prefix can be adjusted easily in the code I have left it out of the names in this wiki, but included it in examples to make demonstrating easier.
- Commands are case insensitive, so if you really wanted you could input a command like this: `.sHoW_aLL`, though I'm not sure why you'd want to. But hey, you do you. <br/> (Parameters may or may not be case sensitive. It varies)
- Square brackets ( [ ] ) mean that the parameter is optional.
- Aliases are alternative names for the command. I'm forgetful and a little lazy, so I like to have alternatives - chances are that I'll remember at least one of them. :)
  * E.g. `.showall`, `.list`, `.listall`, `.list_all`, and `.seeall` can all be used in place of `.show_all`

I reference the Storyteller a few times below. In case anyone is confused: that's the name for a Game Master (GM) in the Vampire the Masquerade system.

Commands fall into 4 general categories:
- [Dice](#dice)
- [Notes](#notes)
- [Stats](#stats) \*\*
- [Miscellaneous](#miscellaneous)

\*\* Additional info, including a list of stat names and shortcuts, **[here.](#stats-and-stat-names)**

## All Commands

<details open>
<summary> Commands List </summary>
<br>

| Command | Description | Aliases |
|---------|-------------|---------|
| [basicroll](#basicroll) | Roll dice for VtM v5, with a plain-text output. | basic, br |
| [**note**](#notes) | A group of commands. Called with `.note <command> [parameters]` <br/> Not entering a command pulls up a help message. | **notes** |
| [󠀠󠀠&nbsp; note _delete_](#note-delete) | Delete one or more notes. _(Anyone can use this; to be changed in future.)_ | _remove, del_ |
| [&nbsp; note _edit_](#note-edit) | Edit an existing note, which over-writes the current one. User-locked. | _update, change, modify_ |
| [&nbsp; note _help_](#note-help) | Pulls up the list of commands for the note group, with information on what each of them do. | _info_ |
| [&nbsp; note _list_](#note-list) | Show a list of all notes in the server. | _all_ |
| [&nbsp; note _read_](#note-read) | Read an existing note. | _see, view, select_ |
| [&nbsp; note _write_](#note-write) | Write a new note. | _make, new_ |
| [peacock](#peacock) | Post a random picture or gif of a peacock. | peacocks |
| [ping](#ping) | Pong! Check the latency. |  |
| [plus](#plus) | Increase one of the user's stats (default: 1). | add |
| [qroll](#qroll) | Roll dice for VtM v5 using quantum number generation, with a plain-text output. | randroll, qr, quantum, random |
| [register](#register) | Register the user, and optionally add stats. | reg, regnew, new |
| [register_full](#register_full) | Register the user, prompting the user to enter values for some of their stats. | regfull |
| [remove](#remove) | Remove a player from the database. (Bot owner/Storyteller only) | rem, delete, del |
| [roll](#roll) | Roll dice for VtM v5, with a fancy embed for the output. | r, v5, m5, ... <details> <summary> see more </summary> <br> v5roll, m5roll, roll5e, rollv5 </details> |
| [show](#show) | Show one or more of the user's stats. Can @mention to check someone else's stats. | see |
| [show_all](#show_all) | Show one or more stats for all players in the server. | showall, list, listall, list_all, seeall |
| [stain](#stain) | Increase the user's Stains (default: 1). | st, stains, stian |
| [update](#update) | Update or enter one or more of the user's stats. Auto-registers the user if new. | set, change |
| [update_other](#update_other) | Use @mention to change the stats for someone else. (Bot owner/Storyteller only) | updateother, set_other, setother, so |

</details>


&nbsp;
## Dice
<details open>
<summary> Dice Commands Table </summary>
<br>

| Command | Description | Aliases |
|---------|-------------|---------|
| [basicroll](#basicroll) | Roll dice for VtM v5, with a plain-text output. | basic, br |
| [qroll](#qroll) | Roll dice for VtM v5 using quantum number generation, with a plain-text output. | randroll, qr, quantum, random |
| [roll](#roll) | Roll dice for VtM v5, with a fancy embed for the output. | r, v5, m5, ... <details> <summary> see more </summary> <br> v5roll, m5roll, roll5e, rollv5 </details> |

</details>

<details>
<summary> Example </summary>
<br>

![Rolling some dice](https://cdn.discordapp.com/attachments/823615456605896754/844664028843737138/unknown.png)

</details>

### basicroll
Aliases: _basic, br_ <br/>

**Usage**: `basicroll <total # of dice> <# of hunger dice> <# of successes required> [<comment>]`
> Roll some dice! This version presents your results in plain text. If your hunger stat has been saved in the database, you can input `y` or `yes` for `<# of hunger dice>`, and it will automatically apply your saved stat to the roll. Examples are probably easier than a long-winded explanation. <br/> <br/> Examples:
> - **`.basicroll 6 2 0 Storyteller why are you sus?`** is used for my Dexterity(3) + Athletics(3) check (total = 6), where my hunger is 2 and the Storyteller hasn't told me the DC. This will roll 4 normal dice and 2 hunger dice. The comment at the end is included along with the results of the roll. :)
> - **`.basicroll 3 y 2`** uses my saved hunger stat instead of me having to specify the number. My total number of dice is 3, and the DC is 2. If my saved hunger stat is higher than the total dice, it will only roll as many as the total (i.e. if my hunger is 4, it will only roll 3 dice).

### qroll
Aliases: _randroll, qr, quantum, random_ <br/>

**Usage**: `qroll <total # of dice> <# of hunger dice> <# of successes required> [<comment>]`
> The same as [`basicroll`](#basicroll), but uses quantum number generation to produce truly random numbers (or as close to true random as science can get!) A bit slower than [`basicroll`](#basicroll), but if the pseudo-RNG gods hate you, why not try the luck of quantum magnetic fluctuations in a vacuum? <br/> <br/> For more information on how this works, you can check out the PyPI for the [quantumrandom python module](https://pypi.org/project/quantumrandom/); or go straight to the [ANU (Australian National University) QRNG website.](https://qrng.anu.edu.au/)

### roll
Aliases: _r, v5, m5, v5roll, m5roll, roll5e, rollv5_ <br/>

**Usage**: `roll <total # of dice> <# of hunger dice> <# of successes required> [<comment>]`
> The syntax for the command and the code behind the scenes is the same as [`basicroll`](#basicroll), but this puts the output in an embed with a thumbnail of the player's avatar picture, to make it easy to tell at a glance whose roll it is.

&nbsp;
## Notes

<details open>
<summary> Notes Commands Table </summary>
<br>

| Command | Description | Aliases |
|---------|-------------|---------|
| [**note**](#notes) | A group of commands. Called with `.note <command> [<parameters>]` <br/> Not entering a command pulls up a help message. | **notes** |
| [󠀠󠀠&nbsp; note _delete_](#note-delete) | Delete one or more notes. _(Anyone can use this; to be changed in future.)_ | _remove, del_ |
| [&nbsp; note _edit_](#note-edit) | Edit an existing note, which over-writes the current one. User-locked. | _update, change, modify_ |
| [&nbsp; note _help_](#note-help) | Pulls up the list of commands for the note group, with information on what each of them do. | _info_ |
| [&nbsp; note _list_](#note-list) | Show a list of all notes in the server. | _all_ |
| [&nbsp; note _read_](#note-read) | Read an existing note. | _see, view, select_ |
| [&nbsp; note _write_](#note-write) | Write a new note. | _make, new_ |

</details>


### note
Aliases: _notes_ <br/>

**Usage**: `note <subcommand> <parameters>`
> This is a special type of command known as a command group. Really all it means is all commands concerning notes start with `note`, and then the specific subcommand. Very complex, I know. <br/> <br/> If you just use `.note` with no subcommand it will pull up a help message with a list of all the subcommands, and a brief description of how to use them. It's the same message for when you use [`note help`](#note-help).
>
> Please be aware that **note titles are case sensitive**.

### note delete
Aliases: _remove, del_ <br/>

**Usage**: `note delete <note title(s), separated, by, commas>`
> Delete one or more notes. Sends a message asking if you're sure to confirm before actually deleting anything. Currently set so anyone can delete any note in the server, which is probably something I might want to change later.

### note edit
Aliases: _update, change, modify_ <br/>

**Usage**: `note edit <note title>`
> The bot sends the body of the note to the chat for the user to copy/pasta, make what edits they want, and then send it back. Edits are currently user-specific, so only the original author can edit a particular note. (In future may implement it so admins or users granted permission can also edit notes.)

### note help
Aliases: _info_ <br/>

**Usage**: `note help`
> Pulls up a help message with a list of all the subcommands, and a brief description of how to use them. It's the same message for when you use [`note`](#note) without any subcommands.

### note list
Aliases: _all_ <br/>

**Usage**: `note list`
> Pulls up a list of titles for all notes in the server.

### note read
Aliases: _see, view, select_ <br/>

**Usage**: `note read <note title>`
> Lets you read the contents of the note, as well as see who wrote it, when, and whether it has been edited.

### note write
Aliases: _make, new_ <br/>

**Usage**: `note write <note_title*> <content of the note>`
> Write a note! The first word is the title, and everything else is the contents. Can include special characters, paragraph breaks, and emojis - but only the default emojis or ones from a server that the bot is in will actually work. <br/> <br/> \* `<note_title>` can only be one word.

&nbsp;
## Stats

Information on stat names can be found **[here.](#stats-and-stat-names)**

<details open>
<summary> Stats Commands Table </summary>
<br>

| Command | Description | Aliases |
|---------|-------------|---------|
| [plus](#plus) | Increase one of the user's stats (default: 1). | add |
| [register](#register) | Register the user, and optionally add stats. | reg, regnew, new |
| [register_full](#register_full) | Register the user, prompting the user to enter values for some of their stats. | regfull |
| [remove](#remove) | Remove a player from the database. (Bot owner/Storyteller only) | rem, delete, del |
| [show](#show) | Show one or more of the user's stats. Can @mention to check someone else's stats. | see |
| [show_all](#show_all) | Show one or more stats for all players in the server. | showall, list, listall, list_all, seeall |
| [stain](#stain) | Increase the user's Stains (default: 1). | st, stains, stian |
| [update](#update) | Update or enter one or more of the user's stats. Auto-registers the user if new. | set, change |
| [update_other](#update_other) | Use @mention to change the stats for someone else. (Bot owner/Storyteller only) | updateother, set_other, setother, so |

</details>

### plus
Aliases: _add_ <br/>

**Usage**: `plus <stat name> [<positive or negative #>]`
> Makes a stat go up (or down) by however many values. Default is 1.

### register
Aliases: _reg, regnew, new_ <br/>

**Usage**: `register [<stat name> <stat #>, [<2nd stat name> <2nd stat #>, <3rd stat name> <3rd stat #>, etc.]]`
> Register the player in the database. One or more stats may be added at the same time (separated by commas), or it just saves the user's basic information and stats can be added later. <br/> <br/> Example: <br/> **`.register hunger 2, hum 7, stain 0`** will set the user's Hunger stat at 2, their Humanity at 7, and their Stains at 0.

### register_full
Aliases: _regfull_ <br/>

**Usage**: `register_full` (wait for prompt to input stats)
> Want to add your stats as a new player but don't know or can't remember their names? Or maybe you're just feeling lazy, we don't judge! With this command the bot will send a message prompting the player to send back some numbers in a certain order to magically get added to the database.

### remove
Aliases: _rem, delete, del_ <br/>

**Usage**: `remove [<@user>]`
> Delete a player from the database. You can leave it blank, in which case it is your information that will be deleted; or @mention another user to delete theirs. This command can only be used by the Storyteller and the bot owner. <br/> <br/> (My function for that is a little janky. Eventually I'd like to have a server settings table in the database, and one or more people can be registered with these permissions through that.)

### show
Aliases: _see, view_ <br/>

**Usage**: `show [@user] [<stat name(s), separated, by, commas>]`
> Show one or more of the user's stats. Can @mention to check someone else's stats. Leave blank to show all of that user's stats. <br/> <br/> Examples are easier than trying to explain properly. <br/> **`.show`** brings up a list of all of your stats. <br/> **`.show <@user>`** brings up a list of all of the @mentioned user's stats <br/> **`.show hunger`** brings up your hunger stat; **`.show hunger, stains, humanity`** will bring up your hunger, stains, and humanity stats respectively <br/> **`.show <@user> total willpower`** brings up the @ mentioned user's total willpower; **`.show <@user> total willpower, superficial`** brings up the @mentioned user's total willpower and superficial damage stats, respectively. <br/> <br/> Make sense? I sure hope so.

### show_all
Aliases: _showall, list, listall, list_all, seeall_ <br/>

**Usage**: `show_all [<stat name(s), separated, by, commas>]`
> Basically the same as [`show`](#show) except it shows all stats (if left blank) or one or more stats (if one or more stat names are listed) for everyone in the server.

### stain
Aliases: _st, stains, stian_ <br/>

**Usage**: `stain [positive or negative number]`
> Basically the same as [`plus`](#plus) except it only increases/decreases Stains. Default is 1. <br/> <br/> Example: <br/> **`.stain`** will increase my stains by 1 <br/> **`.stain 2`** will increase my stains by 2 <br/> **`.stain -3`** will _decrease_ my stains by 3 <br/> <br/> _Yes, one of the aliases is a typo, because I make it a lot. Don't judge me. >:(_

### update
Aliases: _set, change_ <br/>

**Usage**: `update <stat name> <stat #>, [<2nd stat name> <2nd stat #>, etc.]`
> Allows you to update and/or set one or more of your stats. Examples: <br/> **`.update humanity 5`** sets your humanity to 5 <br/> **`.update hunger 4, aggravated 2, willpower 3`** sets your hunger to 4, your aggravated damage to 2, and your current willpower to 3

### update_other
Aliases: _updateother, set_other, setother, so_ <br/>

**Usage**: `update <@user> <stat name> <stat #>, [<2nd stat name> <2nd stat #>, etc.]`
> Much like [`update`](#update), except you @mention the user whose stats you want to change. Currently set up so you can use it to change your own stats (if you feel like being extra by @mentioning yourself), but only the Storyteller and bot owner can use it to set someone else's stats.

&nbsp;
## Miscellaneous

<details open>
<summary> Miscellaneous Commands Table </summary>
<br>

| Command | Description | Aliases |
|---------|-------------|---------|
| [peacock](#peacock) | Post a random picture or gif of a peacock. | peacocks |
| [ping](#ping) | Pong! Check the latency. |  |

</details>

### peacock
Aliases: _peacocks_ <br/>

**Usage**: `peacock`
> Got peacocks on the brain? (Don't we all?) Share them with the world (or at least the server) with this command, to send a peacock image to the chat!

### ping
**Usage**: `ping`
> Check out that latency so you can yell at the bot owner when things are slow. _(Note: please don't yell at the bot owner, they will cry.)_

&nbsp;
## Stats and Stat Names


List of currently integrated stats:
* Hunger
* Humanity
* Stains
* Current Willpower
* Total Willpower
* Superficial Damage
* Aggravated Damage
* Health

No one wants to write out **`.update aggravated damage 1`** every time they take a bad hit, especially when something like **`.set agg 1`** is so much simpler and faster. But remembering specific shortcuts for a stat takes up precious brainpower - brainpower you could be using for your game!

**I got you, fam.**

Or at least, I hope I got you. I've tried. I have made long lists of synonyms and shortcuts for the various stats, as many as I could think of, so you don't have to!

I will also make a table to put here that includes all of them, in case you'd prefer to see it rather than just guess. I haven't made it quite yet though, so stay tuned.

&nbsp;
-- _More information to come_ -- <br/>
&nbsp;

&nbsp;
**[Take me back to the top ^](#commands)**
&nbsp;