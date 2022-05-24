> ⚠️ This documentation is compatible with version `1.3.2` or previous.

# Legends

| Type | Description |
| --- | --- |
| ¹ | Requires **Helper** role permissions. |
| ² | Requires **Officer** role permissions. |
| ³ | Requires **Moderator** role permissions. |
| ¨ | Requires **Founder** role permissions. |

# All commands

| Command | Alias |
| --- | --- |
| [`promote`](#command-promote) | `p` |
| [`purge`](#command-purge) | - |
| [`verify`](#command-verify) | `v` |
| [`user_info`](#command-user-info) | `ui` |
| [`headcount`](#command-headcount) | `hc` |
| [`key_check`](#command-key-check) | `kc` |
| [`key`](#command-key) | `k` |
| [`afk`](#command-afk) | `afk` |
| [`demote`](#command-demote) | `d` |
| [`update_database`](#command-update-database) | `ud` |

---

### Command: `Promote`¹²³¨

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

### Command: `Purge`¹²³¨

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

### Command: `Verify`¹²³¨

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

### Command: `User Info`¨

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

---

### Command: `Headcount`

> Go back to [top](#all-commands) of documentation.

```shell
Usage:
   -hc <type>

Aliases:
   hc, headcount

Description:
   Start a new raid headcount on server, this command requires organizer permissions.

Parameters:
   type: raid type (string)

Example:
   -hc o3
```

---

### Command: `Key Check`

> Go back to [top](#all-commands) of documentation.

```shell
Usage:
   -kc

Aliases:
   kc, key_check

Description:
   Start a quick key check, displaying all registered keys from raids.

Parameters:
   -

Example:
   -kc
```

---

### Command: `Key`

> Go back to [top](#all-commands) of documentation.

```shell
Usage:
   -k <amount> <type[]>
   -k <amount> <socket_guild_user> <type[]>

Aliases:
   k, key

Description:
   Notify all organizers when a raider is willing to pop a key.

Parameters:
   amount: number of keys (int)
   type: ket type (string)
   socket_guild_user: user mention (SocketGuildUser)

Examples:
   -k 1 inc
   -k 2 sword
   -k 3 vial
   -k 9 shatters
   -k 20 lh
   -k 5 @User fungal
```

---

### Command: `AFK`

> Go back to [top](#all-commands) of documentation.

```shell
Usage:
   -afk <type> <location[]>

Aliases:
   raid, afk

Description:
   Start a new raid on server, this command requires organizer permissions.

Parameters:
   type: raid type (string)
   location: location of raid (string[])

Examples:
   -afk o3 uss3 demon
   -afk shatters uss3 right
```

---

### Command: `Demote`¹²³¨

> Go back to [top](#all-commands) of documentation.

```shell
Usage:
   -d <socket_guild_user>

Aliases:
   d, demote

Description:
   Demotes a raider to a lower role, this command requires moderation permissions.

Parameters:
   socket_guild_user: user mention (SocketGuildUser)

Example:
   -d @User
```

---

### Command: `Update Database`¨

> Go back to [top](#all-commands) of documentation.

```shell
Usage:
   -ud

Aliases:
   ud, update_database

Description:
   Fetch and update all raiders that aren't registered on database.

Parameters:
   -

Example:
   -ud
```