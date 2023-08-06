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

see [ModCallBacks doc](https://moddingofisaac.com/docs/rep/enums/ModCallbacks.html)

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

# rooms

## running lua on a per room basis
best way I've found is by directly referencing the name. 

if you add custom rooms in your mod, you should add a unique identifier code to the name, and then use this helper function
```lua
local function roomHasCode(code)
    return string.match(level:GetCurrentRoomDesc().Data.Name, code)
end
```
name your room something like `<mod name>-<chapter name><number> <room name>`, make sure each room has a unique code like this at the start of the name

ex: `fortNfail-BSMT12 tax evasion`

i recommend 4 letter abbreviations for the floor as so

<details>
  <summary>click to open</summary>
chapter 1:
BSMT **Basement**,
CLLR **Cellar**,
BRBS **Burning Basement**

chapter 1.5:
DNPR **Downpour**,
DRSS **Dross**

chapter 2:
CAVE **Caves**,
CTCM **Catacombs**,
FLCV **Flodded caves**

chapter 2.5:
MINE **Mines**,
ASHP **Ashpit**

chapter 3:
DPTH **Depths**,
NCRO **Necropolis**,
DNDP **Dank Depths**

chapter 3.5:
MSLM **Mausoleum**,
GHNA **Gehenna**

chapter 4:
WOMB **Womb**,
UTRO **Utero**,
SCWB **Scarred womb**

chapter 4.5:
HUSH **???**,
CPSE **Corpse**

chapter 5:
CDRL **Cathedral**,
SHEO **Sheol**

chapter 6:
CHST **Chest**,
DKRM **Dark Room**

ENDGAME:
VOID **The Void**,
HOME **Home**
</details>

then in a callback like [MC_POST_NEW_ROOM](https://moddingofisaac.com/docs/rep/enums/ModCallbacks.html#mc_post_new_room) run

```lua
if roomHasCode("<code>") then
  --code to run when in room
end
```

the code is the start of the name like "fortNfail-BSMT12" in the earlier example

