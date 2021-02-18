# Oath

## Functions

**`oath.gainAff()`** 
 - Runs when an aff is gained. Adds affliction to `oath.affs` and displays the change.
 - Runs on: `gmcp.Char.Afflictions.Add`.
 - Fires: `oath got aff`, argument: affliction name.

**`oath.loseAff()`**
 - Runs when an aff is lost. Removes affliction from `oath.affs` and displays the change.
 - Runs on: `gmcp.Char.Afflictions.Remove`.
 - Fires: `oath lost aff`, argument: affliction name.

**`oath.newAffs()`**
 - Runs on a `DIAGNOSE`. Updates `oath.affs` accordingly and displays all changes.
 - Runs on: `gmcp.Char.Afflictions.List`.
 - Fires: `oath got aff`, argument: affliction name, `oath lost aff`, argument: affliction name.

**`oath.prompt()`**
 - Returns a string ready for use in a `cecho`, displaying an abbreviated list of current afflictions.

*Usage:*
```lua
cecho(oath.prompt())
[ PARA ast IMP froz(3) PR rl1 ]
```
