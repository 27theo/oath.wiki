# Oath

## Config

### oath.time
 - Time before a class is automatically "undetected".
 - Default: 12 seconds.

### oath.swaps
 - Table containing functions for swapping afflictions. 
 - Example swap for waterlord is included in the package.

## Tables

### oath.affs
 - Contains player's current afflictions.

*For example:*
```lua
oath.affs = {
  paralysis = true,
  impatience = true,
}
-- Player has paralysis and impatience.
```

### oath.ignore
 - Contains afflictions to outright not track. 

*For example:*
```lua
oath.ignore = {
  insomnia = true,
  blindness = true,
  deafness = true,
}
```

### oath.abbreviate
 - Contains affliction abbreviations for use by the `oath.prompt()` function.

*For example:*
```lua
oath.abbreviate = {
  paralysis = "PARA",
  asthma = "ast",
  clumsiness = "clum",
  prone = "PR!",
  damagedleftleg = "LL2",
}
```

## Functions

### oath.active(class)
 - Returns whether or not given `class` is active, boolean format.

### oath.count(table)
 - Given a table of afflictions, returns how many the player currently has.

*Usage:*
```lua
oath.affs = {paralysis = true, impatience = true, asthma = true, slickness = true}
display(oath.count({"paralysis", "slickness", "anorexia"}))
2
```

### oath.set(table)
 - Given a set of key-value pairs, where key is affliction and value is priority, sets serverside priorities accordingly.

*Usage:*
```lua
oath.set({
  paralysis = 1,
  impatience = 2,
  asthma = 3,
})
-- This code would set paralysis to priority 1, impatience to 2, asthma to 3.
```

### oath.prompt()
 - Returns a string ready for use in a `cecho`, displaying an abbreviated list of current afflictions.

*Usage:*
```lua
cecho(oath.prompt())
[ PARA ast IMP froz(3) PR rl1 ]
```

### oath.gainAff()
 - Runs when an aff is gained. Adds affliction to `oath.affs` and displays the change.
 - Runs on: `gmcp.Char.Afflictions.Add`.
 - Fires: `oath got aff`, argument: affliction name.

### oath.loseAff()
 - Runs when an aff is lost. Removes affliction from `oath.affs` and displays the change.
 - Runs on: `gmcp.Char.Afflictions.Remove`.
 - Fires: `oath lost aff`, argument: affliction name.

### oath.newAffs()
 - Runs on a `DIAGNOSE`. Updates `oath.affs` accordingly and displays all changes.
 - Runs on: `gmcp.Char.Afflictions.List`.
 - Fires: `oath got aff`, argument: affliction name, `oath lost aff`, argument: affliction name.

### oath.add(class)
 - On first call, creates a timer for given `class` and displays detection to player. 
 - On consequent calls (while the timer is running) the timer is restarted.
 - This is the function called in class detection triggers.
 - Fires: `oath got class`, argument: class name.

### oath.close(class)
 - Closes timer for `class`, deactivating priority management for the class. 
 - Fires: `oath lost class`, argument: class name.

