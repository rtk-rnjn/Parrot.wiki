# Getting Started

## Why you need Parrot?
- Parrot can help in moderation
- Parrot helps you in understanding the programming
- Parrot helps your server in growth with unique features

## Do I really Need Parrot?
- "Parrot is cool, but I don't trust my mod team." Then NO
- "I don't understand English much." Then NO
- "I will kick the bot, if I stuck somewhere." Then NO

> This bot is for those, who understand Server Management from top to down, left to right... Not for those, who blindly give Administrator permission to anyone then adding other Security bots.

## I am ready!
Once you understand the Discord Permission Management all you need at least `Manage Server` permission to add the bot:

**https://discord.com/api/oauth2/authorize?client_id=800780974274248764&permissions=0&scope=bot%20applications.commands**

## Permission?
Parrot is multi-purpose bot! Give permission accordingly. **If you are using bot for the moderation then, it is advised to put the bot just below the moderator role and above the muted role (if set).**

## Entry Point
Just like other bots, Parrot do have `help` command.
```
@Parrot#9290 help
```
### 1. Bot prefix
Mentioning bot every time is clumsy and *ugly*.

To set prefix: `@Parrot#9290 config prefix <YOUR_PREFIX_HERE>`

Example: `@Parrot#9290 config prefix !p`

> Note: Prefix you set must not exceed 6 character limit, and it is cAsE sEnSiTivE

### 2. Mute Role
Mute role is required as to mute the Member of the server (for no given time). In the recent change in the Discord API it is advised to use `timeout` instead.

To set mute role: `!p config muterole <ROLE>`

Example: `!p config muterole @Muted`

### 3. Mod role
Moderator is Moderator. This setting is optional. Either give the permission to your moderator or set the mod role. Example, member with Manage Messages or Mod Role can use the `purge` command.

To set mute role: `!p config modrole <ROLE>`

Example: `!p config modrole @Moderator`

### 4. Global Chat
If you decide to connect your server to `#global-chat`. Just do `!p config gsetup`. If you get permission error, give the permission to bot and try again, else report it.
