### Economy
To get economy integration you need to add [Vault](https://www.spigotmc.org/resources/vault.34315/) to your plugins directory

### Config
The config comes pre configured for basic use cases.

Default config:

**When we are talking about the worldborder we are talking about the VANILLA MINECRAFT worldborder. And NOT the worldborder from the worldborder plugin. This plugin is no longer maintained and because of that i will not add support for it.**

```yml
message:
  initteleport: "&aSearching for safe location to teleport to..."
  #Used when teleport delay is larger than 0. This supports placeholders
  #valid placeholders: %hp (hours partial) %mp (minutes partial) %sp (seconds partial) %h (total hours) %m (total minutes) %s(total seconds)
  initteleport_delay: "&aYou will be teleported in &6%s seconds. &aDo not move!"
  teleport_canceled: "&aYou moved! Teleportation canceled"
  teleport: "&bA safe place has been found! Teleporting..."
  depleted_queue: "&6Locations queue depleted... Forcing generation of a new location"
  #valid placeholders: %hp (hours partial) %mp (minutes partial) %sp (seconds partial) %h (total hours) %m (total minutes) %s(total seconds)
  countdown: "&cYou cannot teleport for another &6%mp minutes %sp seconds"
  #valid placeholders: %world
  no_world_permission: "&cI am sorry, you cannot rtp in %world"
  empty_queue: "&cThere are no locations available for this world! Try again in a bit or ask an admin to reload the config."
  economy:
    insufficient_funds: "&cYou do not have enough money to rtp!"
    payment: "&aYou just paid &b%price &ato rtp!"
#The amount of pre-generated locations in the queue
queue:
  size: 5
  #The delay in ticks (20 ticks = 1 second) for the queue to kick in, lower is faster but searching at the same time as teleporting the player
  #can be heavy on the server, if the player that just got teleported also needs to generate chunks. So generally not a bad idea to delay it a least a little bit
  init_delay: 60
worlds:
  world:
    #Use the worldborder (if set) for offset. This is the vanilla worldborder.
    use_worldborder: true
    #Wether or not the user needs the rtp.world.<worldname> permission
    needs_world_permission: false
    #Radus and offset will be ignored if use_worldborder is true.
    radius: 21474836
    offsetX: 0
    offsetZ: 0
teleport:
  #m = minutes, s = seconds
  #default: "60m"
  cooldown: "60m"
  #default: "0s"
  delay: "0s"
  cancel_on_move: true
#Plugins to take into consideration when teleporting. A player will not be teleported in those regions
#Currently supports Factions (FactionsUUID), WorldGuard, GriefPrevention
#If you want more plugins to be supported: https://github.com/DarkEyeDragon/RandomTeleport/issues
plugins:
  - "Factions"
  - "WorldGuard"
  - "GriefPrevention"
debug:
  #Safe location added for world(3/5)
  #Location removed from world(2/5)
  show_queue_population: true
economy:
  price: 0
```

`message` this section is just the messages of various messages displayed to the user. They all support color codes and and some allow special codes for example worlds and player names

`queue`this is where all the magic happens. 
The `size`is the total amount of locations to be pre generated for you. Bigger queues take to longer to populate initially but have the benefit of not being depleted when a lot of rtp's are happening. 5 is fine for small to medium servers. Depending on your setup.

Larger rtp radiuses improve the chance of finding a safe location. So if you have a small radius or a world with lots of unsafe spots consider increasing the queue size as it will take longer to find a suitable spot.

`init_delay` is the delay before a new location will be searched for. This delay is to prevent spikes in cpu usage. Generating chunks as the player rtp's is heavy on the server. And then at the same time starting a search for new locations can cause TPS drops on less performant servers. The initial value should work in most cases. Alter at own risk.

the `worlds` section is quite self explanitory. This is where you add the worlds that you want people to be able to rtp in.
No one can rtp in worlds that are not on this list. Not even OP's. This is a hardcoded limit to prevent having to generate locations for every loaded world. 

**Note** As mentioned in the config comments. The `offset` and `radius` are ignored if use_worldborder is set to true. In the default world the number is just set to show what it could be. Changing it will have no effect if you have a worldborder.

The `teleport` section is the section that deals with the actual teleporting aspect of RTP. Its self explanatory so I wont go into details.

The `plugins` section deals with what plugins to load. 
These are used when searching for locations. If you have WorldGuard added to the list it will never teleport you to world guard regions. If you have GriefPrevention added it will never teleport you to claimed area's. Note that only plugins listed in the config are valid. If you need support for other plugins feel free to make an issue.

`debug` adds settings if you want to show the debug messages.

`economy` the price of an RTP, if set to 0 nothing will be charged and the economy messages will not be shown.