Welcome to the TF2-BaseObject-Hook wiki!

# Natives
## `TF2BH_PlayerDetonateObjectOfType`
* Detonate spectific buildings belonging to a player.
* If you want to ignore sapper or disabled state, set `force` to true.
* NOTE: Of course, it affects to player's object list. Be careful when using `TF2Util_GetPlayerObjectCount` and `TF2Util_GetPlayerObject`.

## `TF2BH_PlayerGetObjectOfType`
* Return player's object by type and mode.
* Useful than using `FindEntityByClassname` and check builder.

## `TF2BH_ObjectDestroyScreens`
* Destroy object's screen(dispenser). That's all.

## `TF2BH_PlayerRemoveAllObjects`
* Remove player's all objects.
* If you need to explode them, set `explode` to true.