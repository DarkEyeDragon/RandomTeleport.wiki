# Commands
* `[arg]` Optional
* `<arg>` Required

## User Commands

### RTP Command

/rtp [player] [world]

**Permission**

`rtp.teleport.self` Allows for the basic /rtp command to be used

`rtp.teleport.other` Allows for /rtp [player]

`rtp.teleport.world` Allows for /rtp [world]

## Admin Commands

### Reload

/rtp reload

**Permission**

`rtp.admin.reload` Reload the config and repopulate the queues

### Remove world

/rtp removeworld

**Permission**

`rtp.admin.removeworld`

### Reset Cooldown Command

/rtp resetcoodown <player> 

Removes the cooldown of a player

**Permission**

`rtp.admin.resetcooldown`

### Set Price Command

/rtp setprice

Set the cost of rtp (vault required)

### Command

`rtp.admin.setprice`

# Permissions

## Worlds
When adding worlds you'll need to provide a `needs_world_permission`value in the config or the command. When this is set to true you'll need to add that world as a permission node to the group/player `rtp.world.<worldname>` 
**example:** rtp.world.testworld1