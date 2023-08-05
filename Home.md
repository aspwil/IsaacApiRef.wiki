THIS IS A REFERENCE FOR CODE FOR SPECIFIC ACTIONS, ITS USEFUL, BUT NOT A FULL SIZED TUTORIAL.

fields you need to fill out are marked with "`<description>`"

# Basics

## setup
```lua
local mod = RegisterMod("<mod name>", 1)
local game = Game()
local room = game:GetRoom()
local level = game:GetLevel()
```

## callback structure

```lua
function mod:<callback name>()
  <code to run>
end
mod:AddCallback(ModCallbacks.<callback name>, mod.<callback name>)
```
I recommend naming the function name the same thing as the modcallbacks enum.

see [https://moddingofisaac.com/docs/rep/enums/ModCallbacks.html](ModCallBacks doc)

# spawning entities

## pedestals
spawn a pedestal item:
```lua
Isaac.Spawn(EntityType.ENTITY_PICKUP, PickupVariant.PICKUP_COLLECTIBLE, CollectibleType.<item name>, <POS>, Vector(0,0), nil)
```
if you need to alter the pedestal item after spawn, to be a shop etc.
```lua
local pedestal = Isaac.Spawn(EntityType.ENTITY_PICKUP, PickupVariant.PICKUP_COLLECTIBLE, CollectibleType.<item name>, <POS>, Vector(0,0), nil):ToPickup()
pedestal.AutoUpdatePrice = false --stops price from changing
pedestal.Price = PickupPrice.PRICE_TWO_HEARTS
```
see [EntityPickup doc](https://moddingofisaac.com/docs/rep/EntityPickup.html?h=entitypickup)




