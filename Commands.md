### Legends

| Type | Description |
| --- | --- |
| ¹ | Requires **Helper** role permissions. |
| ² | Requires **Moderator** role permissions. |
| ³ | Requires **Founder** role permissions. |

# All commands

| Command | Alias |
| --- | --- |
| [`promote`](#command-promote) | `p` |
| [`purge`](#command-purge) | - |
| [`verify`](#command-verify) | `v` |
| [`user_info`](#command-user-info) | `ui` |

---

# Command: `Promote`¹²³

> Go back to [top](#all-commands) of documentation.

```shell
Usage:
   -p <socket_guild_user>

Aliases:
   p, promote

Description:
   Promotes a raider to a higher role, this command requires moderation permissions.

Parameters:
   socket_guild_user: user mention (SocketGuildUser)

Example:
   -p @User
```

---

# Command: `Purge`¹²³

> Go back to [top](#all-commands) of documentation.

```shell
Usage:
   -purge <amount> <?message_ids[]>

Alias:
   purge

Description:
   Purges all messages from a channel, this command requires moderation permissions.

Parameters:
   amount: number of messages to purge from current channel (int)
   message_ids (optional): message IDs to be ignored during purge procedure (ulong[])

Examples:
   -purge -1
   -purge -1 958193559083810828
   -purge 10 958193559083810828 958193615266521138
```

---

# Command: `Verify`¹²³

> Go back to [top](#all-commands) of documentation.

```shell
Usage:
   -v <ign> <socket_guild_user>

Aliases:
   v, verify

Description:
   Verifies a new raider, this command requires moderation permissions.

Parameters:
   ign: user IGN (string)
   socket_guild_user: user mention (SocketGuildUser)

Example:
   -v User @User
```

---

# Command: `User Info`³

> Go back to [top](#all-commands) of documentation.

```shell
Usage:
   -ui <socket_guild_user>

Aliases:
   ui, user_info

Description:
   Check if current socket guild user is found on guild context.

Parameters:
   socket_guild_user: user mention (SocketGuildUser)

Example:
   -ui @User
```