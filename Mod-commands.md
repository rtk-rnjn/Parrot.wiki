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

**Syntax:** `ban <member> [days] [reason]`

**Example:** `$ban @Ritik too annoying` | `$ban @Ritik 1 toxic`