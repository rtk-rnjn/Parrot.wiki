# Moderator commands

## Role
The role commands consists of several sub-commands. Simply doing `role` won't do anything rather invoke `help role`. Sub commands for the command `role` is documented and explained. You can only use the command if bot has permissions to add roles and as do you or having the moderator role.

---

#### 1. `role bots`
To add/remove roles to all the bots in the server. To add: `+`, `give` or `add`. To remove: `-`, `remove` or `take`. If you use any other operator the command won't work.

**Syntax:** `role bots <operator> <@Role> [reason]`

**Example:** `$role bots add @Bots They all are bots` | `$role bots take @Bots bot role was having admin perms`

---

#### 2. `role humans`
To add/remove roles to all the humans in the server. To add: `+`, `give` or `add`. To remove: `-`, `remove` or `take`. If you use any other operator the command won't work.

**Syntax:** `role humans <operator> <@Role> [reason]`

**Example:** `$role humans add @Humans They all are members` | `$role bots take @Bots they aren't bots`

---

#### 3. `role add`
To add role to the member of the server regardless of bot or human. Bot won't be adding role if the role position is above your top role position, or member's top role position is above your top role position. Also, you can not add role with Moderator Permissions or Administrator Permissions.

**Syntax:** `role add <Member> <Role> [Reason]`

**Example:** `$role add @Ritik "VIP" They are good`

---

#### 4. `role remove`
To remove role to the member of the server regardless of bot or human. Bot won't be removing role if the role position is above your top role position, or member's top role position is above your top role position. Also, you can not remove role with Moderator Permissions or Administrator Permissions.

**Syntax:** `role remove <Member> <Role> [Reason]`

**Example:** `$role remove 741614468546560092 "Friend" He is not my friend`

---

## Ban
To ban the member from the server. You can also ban those people who aren't in the server. The member you are banning must below you in regards of role position and permissions.

**Syntax:** `ban <Member> [Days] [Reason]`

**Example:** `$ban @Ritik too annoying` | `$ban @Ritik 1 toxic`

---

## Unban
To unban the user from the server.

**Syntax:** `unban <Member> [Reason]`

**Example:** `$unban Ritik#9230 he appealed` | `$unban 741614468546560092 they asked for it`

---

## Massban
Similar to Ban command, but you can provide as many user. But must not exceed 10 users. All conditions for the Ban applies.

**Syntax:** `massban [Members] [Reason]`

**Example:** `$massban @Ritik @Krishna kissing in public`

---

## Tempban
To ban member for a specific period of time. After that, the member will be unbanned. All conditions for the ban applies.

**Syntax:** `tempban <Member> <Duration> [Reason]`

**Example:** `$tempban @Ritik 1d for no reason`

---

## Softban
Similar to Tempban but the duration is less than a second. Note you can not soft-ban members who aren't in the server. All conditions for the ban applies.

**Syntax:** `softban <Member> [Reason]`

**Example:** `$softban @Krishna cute`

---

## Kick
To kick the member from the server. The member you are kicking must below you in regards of role position and permissions.

**Syntax:** `kick <Member> [Reason]`

**Example:** `$kick @Ritik`

---

## Masskick
Similar to kick, but you can provide as many user. All conditions for the kick applies.

**Syntax:** `masskick [Members] [Reason]`

**Example:** `$masskick @Ritik @Krishna no dating in the server`

---

## Block
To block the member from the channel. This mainly creates an overwrite of the target, denying the `SEND_MESSAGES` permission. The target you are blocking must be below you in regards of role position and permissions.

**Syntax:** `block <Member> [Reason]`

**Example:** `$block @Ritik spamming in general-chat`

---

## Unblock
To unblock the member from the channel. This mainly neutralize the overwrite of the target, neutralizing the `SEND_MESSAGES` permissions. All condition for the unblock applies.

**Syntax:** `unblock <Member> [Reason]`

**Example:** `$unblock @Ritik appeal`

---

## Clone
To create clone of the channel. Once the command is executed the previous channel will be deleted. If no channel is provided it will clone and delete the current channel.

**Syntax:** `clone [Channel] [Reason]`

**Example:** `$clone #spam too much spam` | `$clone`

---

## Lock
To lock the channel. It could be any Channel (not thread). If no channel is provided it will lock the current channel. The bot creates overwrite in `@everyone` role, and deny `SEND_MESSAGES` permission.

**Syntax:** `lock [Channel] [Reason]`

**Example:** `$lock` | `$lock #general-chat raise of spam`

---

## Unlock
To unlock the channel. It could be any Channel (not thread). If no channel is provided it will unlock the current channel. The bot neutralize the overwrite for `@everyone`, neutralize the `SEND_MESSAGES` permission.

**Syntax:** `unlock [Channel] [Reason]`

**Example:** `$unblock` | `$unblock #general-chat`

---

## Timeout
To mute the member in the entire server. If no duration is provided the bot will add the `Muted` named role (role with no `SEND_MESSAGES` & `ADD_REACTIONS` permissions). Duration can not be more than 28 days (discord limitation). The target you are muting must be below you in regards of role position and permissions.


> NOTE: Bot will be creating overwrite for the `Muted` role on any channel create

**Syntax:** `timeout <Member> [Duration] [Reason]`

**Example:** `$timeout @Ritik` | `$timeout @Ritik 10m get some rest`

---

## Unmute
To unmute the member from the server, if member was previously on timeout or having `Muted` role. All conditions for the Timeout applies.

**Syntax:** `unmute <Member> [Reason]`

**Example:** `$unmute @Krishna` | `$unmute @Ritik appeal`

---

## Nick
To change the nick of the member. The nickname can not exceed more than 32 characters. The target you are moderating must be below you in regards of role position and permissions.

**Syntax:** `nick <Member> <Name>`

**Example:** `$nick @gaygaygay Moderated Name`

---

## Slowmode
To raise slow-mode in the channel. If no channel is provided it will raise the slow-mode in the current channel. Duration must be in seconds, and can not exceed `21600` and must be more than `0`.

**Syntax:** `slomode <seconds> [Channel] [Reason]`

**Example:** `$slowmode 5` | `$slowmode 120 #ads-channel`

---

## Clear
To clean the message, this bulk deletes the message from the text-channel.

**Syntax:** `clear [Amount] [--Flags]

**Example:** `$purge 100 --attachment yes` | `$clear 20 --regex .*` | `$clear 25 --member @Ritik`

---

## Voice
The voice commands consists of several sub-commands. Simply doing `voice` won't do anything rather invoke `help voice`. Sub commands for the command `voice` is documented and explained. You can only use the command if bot has proper permissions and as do you or having the moderator role.

---

#### 1. `voice mute`
To voice mute the member of the server. It won't work if the member isn't in the Voice Channel or Stage Channel.

**Syntax:** `voice mute <Member> [Reason]`

**Example:** `$voice mute @Ritik`

---

#### 2. `voice unmute`
To voice unmute the member of the server. It won't work if the member isn't in the Voice Channel or Stage Channel.

**Syntax:** `voice unmute <Member> [Reason]`

**Example:** `$voice unmute @Ritik`

---

#### 3. `voice deafen`
To voice deafen the member of the server. It won't work if the member isn't in the Voice Channel or Stage Channel.

**Syntax:** `voice deafen <Member> [Reason]`

**Example:** `$voice deafen @Ritik`

---

#### 4. `voice undeafen`
To voice undeafen the member of the server. It won't work if the member isn't in the Voice Channel or Stage Channel.

**Syntax:** `voice undeafen <Member> [Reason]`

**Example:** `$voice undeafen @Ritik`

---

#### 5. `voice kick`
To disconnects the member from the voice-channel, if connected.

**Syntax:** `voice kick <Member> [Reason]`

**Example:** `$voice kick @Ritik`

---

#### 6. `voice ban`
To restrict the member from joining the voice channel. Bot basically creates overwrite for the target, denying `CONNECT` permission.

**Syntax:** `voice ban <Member> [Reason]`

**Example:** `$voice ban @Ritik`

---

#### 7. `voice unban`
To allow the member to join the voice channel. Bot basically removes the overwrite for the target, neutralizing the `CONNECT` permission.

**Syntax:** `voice unban <Member> [Reason]`

**Example:** `$voice unban @Ritik`