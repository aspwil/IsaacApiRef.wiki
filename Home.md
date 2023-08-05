## THIS IS A REFERENCE FOR CODE FOR SPECIFIC ACTIONS, ITS USEFUL, BUT NOT A FULL SIZED TUTORIAL.

fields you need to fill out are marked with "`<description>`"

##setup

```lua
local mod = RegisterMod("<mod name>", 1)
local game = Game()
local room = game:GetRoom()
local level = game:GetLevel()
```

##callback structure

```lua
function mod:<callback name>()
  <code to run>
end
mod:AddCallback(ModCallbacks.<callback name>, mod.<callback name>)
```
make sure the 