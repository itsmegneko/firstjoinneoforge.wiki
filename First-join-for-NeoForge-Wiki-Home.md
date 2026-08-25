# FirstJoinSpawn Wiki

FirstJoinSpawn is a server-side NeoForge mod for Minecraft 1.21.1 that lets server owners control first-join spawning, `/spawn`, named warps, welcome messages, and random teleporting into a configured world.

The mod is designed for servers where the spawn world is separate from the main overworld, such as setups using a world switcher mod.

## Supported Version

- Minecraft: `1.21.1`
- Loader: `NeoForge`
- NeoForge version: `21.1.218+`
- Environment: `Server-side only`

Players do not need to install this mod on their client.

## Main Features

- Set a custom first-join spawn location.
- Send new players to a specific world and location the first time they join.
- Show a welcome message on first join.
- Allow players to use `/spawn`.
- Allow players to use named warps such as `/warp medical`.
- Optional shortcut command for `/medical`.
- Allow players to use `/rtp` into a configured RTP world.
- Block `/rtp` from specific worlds, such as the spawn world.
- Four-second teleport countdown.
- Teleport cancels if the player moves.
- Safe-location checks before teleporting.
- Particle effects and coloured confirmation messages.
- OP-only debug and reset commands for testing first-join behaviour.

## Player Commands

### `/spawn`

Teleports the player to the configured server spawn location.

The teleport uses a countdown:

`You will be teleported in 4...`

Then counts down:

`3... 2... 1...`

If the player moves during the countdown, the teleport is cancelled.

### `/warp <name>`

Teleports the player to a named warp.

Examples:

`/warp spawn`

`/warp medical`

Warps must be created by an OP/admin before players can use them.

### `/medical`

Shortcut command that teleports the player to the `medical` warp.

This only works if an admin has created a warp called `medical`.

Example setup:

`/warp set medical`

Then players can use:

`/medical`

### `/rtp`

Randomly teleports the player into the configured RTP world.

The player cannot choose the RTP world. The world is controlled by the server config/admin commands.

This is useful if players start in a protected spawn world but should RTP into the main overworld.

The mod checks for a safe destination before teleporting.

## Admin Commands

Admin commands require OP permission.

### `/warp set <name>`

Creates or updates a named warp at your current location.

Examples:

`/warp set spawn`

`/warp set medical`

If the warp already exists, it will be updated to your current position.

### `/warp delete <name>`

Deletes a named warp.

Example:

`/warp delete medical`

### `/warp list`

Lists all configured warps.

Example:

`/warp list`

### `/fjs setfirstjoin here`

Sets the first-join spawn location to your current position.

This is where brand-new players will be sent the first time they join.

Example:

`/fjs setfirstjoin here`

### `/fjs setfirstjoin <world> <x> <y> <z> <yaw> <pitch>`

Manually sets the first-join spawn location.

Example:

`/fjs setfirstjoin minecraft:overworld 100 65 100 0 0`

### `/fjs setspawn here`

Sets the normal `/spawn` location to your current position.

This is separate from the first-join spawn.

Example:

`/fjs setspawn here`

### `/fjs setrtpworld <world>`

Sets the world that `/rtp` sends players into.

Example:

`/fjs setrtpworld minecraft:overworld`

Players will always RTP into this configured world, unless RTP is blocked by config rules.

### `/fjs rtpinfo`

Shows the current RTP settings.

Use this to check which world RTP is using and what the current RTP configuration is.

Example:

`/fjs rtpinfo`

### `/fjs debug <player>`

Checks first-join information for a player.

This is useful when testing whether the mod thinks a player has already joined before.

Example:

`/fjs debug Steve`

### `/fjs reset <player>`

Resets a player’s first-join status.

The next time that player joins, they will be treated as a first-time player again.

Example:

`/fjs reset Steve`

### `/fjs markdone <player>`

Marks a player as already handled for first join.

Use this if you do not want a player to receive the first-join teleport again.

Example:

`/fjs markdone Steve`

### `/fjs testfirstjoin [player]`

Tests the first-join teleport flow.

If no player is provided, it tests it on yourself.

Examples:

`/fjs testfirstjoin`

`/fjs testfirstjoin Steve`

### `/fjs reload`

Reloads the config and first-join data from disk.

Example:

`/fjs reload`

### `/fjs save`

Saves the current config and first-join data to disk.

Example:

`/fjs save`

## RTP Behaviour

The `/rtp` command is designed for servers with multiple worlds.

For example:

- Players start in a protected spawn world.
- `/rtp` sends them to the configured survival overworld.
- RTP can be blocked from certain origin worlds to prevent problems.
- Players can still use `/rtp` while already inside the configured RTP world.

Example setup:

`/fjs setrtpworld minecraft:overworld`

## Teleport Countdown

Player teleports use a four-second countdown.

This applies to:

- `/spawn`
- `/warp <name>`
- `/medical`
- `/rtp`

If the player moves before the countdown finishes, the teleport is cancelled.

This helps stop players from accidentally teleporting after starting a command.

## Safe Teleport Checks

The mod checks that teleport destinations are safe before moving the player.

For RTP, it searches for a safe random location in the configured world.

If no safe location is found, the teleport is cancelled and the player is told that no safe destination was found.

If this happens often, increase the RTP attempts in the config file.

Recommended value:

`rtp_attempts = 256`

## Config Files

The mod creates config files on the server after it runs.

Use the config file to check and edit:

- First-join spawn location
- Normal `/spawn` location
- Welcome message
- Named warps
- RTP world
- RTP blocked origin worlds
- RTP radius
- RTP attempts
- Countdown settings

After editing the config file, either restart the server or run:

`/fjs reload`

## Recommended Setup

A common setup is:

1. Stand at your first-join spawn location.
2. Run `/fjs setfirstjoin here`.
3. Stand at your normal spawn location.
4. Run `/fjs setspawn here`.
5. Create useful warps with `/warp set spawn` and `/warp set medical`.
6. Set the RTP destination world with `/fjs setrtpworld minecraft:overworld`.
7. Test first join with `/fjs testfirstjoin`.
8. Save the config with `/fjs save`.

## License

FirstJoinSpawn is licensed under the MIT License.