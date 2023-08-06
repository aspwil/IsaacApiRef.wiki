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

for the position you can use a varaiety of methods, you can preset the spawn based on the rooms, etc. but probs the safest is to use is [Isaac.GetFreeNearPosition()](https://moddingofisaac.com/docs/rep/Isaac.html?h=isaac#getfreenearposition)

# rooms

## running lua on a per room basis
best way I've found is by directly referencing the name. 

if you add custom rooms in your mod, you should add a unique identifier code to the name, and then use this helper function
```lua
local function runByRoomName(table) --given a table of (room name -> function) runs the fuction if the player is currently in the room
    --for each entry in the table
    for code,toRun in pairs(table) do
        --check if current room name has the matching code from the provided table
        if string.match(level:GetCurrentRoomDesc().Data.Name, code) then
            --run the related function
            toRun()
        end
    end
end
```
name your room something like `<mod name>-<chapter name><number> <room name>`, make sure each room has a unique code like this at the start of the name

ex: `fortNfail-BSMT12 tax evasion`

i recommend the 4 letter abbreviations for the chapter names given here:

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
runByRoomName {
    ["<room name code>"] = function () 
        --code to run
    end
    ["<second room name code>"] = function () 
        --code to run in second room
    end
}
```

the code is the start of the name like "fortNfail-BSMT12" in the earlier example

## making pedestal choices

if your spawning pedestals you can assign the [OptionsPickupIndex property](https://moddingofisaac.com/docs/rep/EntityPickup.html#optionspickupindex) to an int > 0 (pedestals with the same value will be delted when the player takes 1 of them)
ex: 
```lua
--spawn item
local pedestal = Isaac.Spawn(EntityType.ENTITY_PICKUP, PickupVariant.PICKUP_COLLECTIBLE, CollectibleType.<item name>, <POS>, Vector(0,0), nil):ToPickup()
--set index group
pedestal.OptionsPickupIndex = 1
```

if you need to get pedestals already spawned in the room use
```lua
--get all pedestals in the room
local pedestals = Isaac.FindByType(EntityType.ENTITY_PICKUP, PickupVariant.PICKUP_COLLECTIBLE)
--set the options pickup so you can only choose 1
for _, pedestal in pairs(pedestals) do
   --cast entity to pickup, and set options index
   pedestal:ToPickup().OptionsPickupIndex = 1
end
```

## re-closing a room
you can re-close an open completed room, but if there is nothing like an enemy in there preventing the room from re-opening, it will immediately reopen. so spawn enemies BEFORE re-closing the doors if you want the doors to stay closed.

this helper function will close the doors in the current room.
```lua
--helper function to close the doors in the current room
local function closeCurrentRoomDoors()
    -- for door number 1-8
    for i = 0, 8 do
        -- get the door
        local door = room:GetDoor(i)
        -- check if the door is not nil (missing)
        if door then 
            -- get the door entity
            local doorEntity = door:ToDoor()
            -- set closed
            doorEntity:Close(true)
        end
    end
end
```
if you want to spawn an item/special thing after the rooms enemies are cleared, you must reset the room to be uncleared or the [MC_PRE_SPAWN_CLEAN_AWARD](https://moddingofisaac.com/docs/rep/enums/ModCallbacks.html?h=clea#mc_pre_spawn_clean_award) callback wont run. do this with:
```lua
--set room uncleared
room:SetClear(false)
```
when the MC_PRE_SPAWN_CLEAN_AWARD callback is run it will spawn the regular room clear reward. as such if you dont want it to drop a pickup, etc in your MC_PRE_SPAWN_CLEAN_AWARD callback `return true` and it will suppress any drops, but it will also suppress spawning things like the trapdoor in the boss-rooms so be careful.




