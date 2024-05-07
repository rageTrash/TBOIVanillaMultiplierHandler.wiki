## GetItem

```lua
function MultiplierManager:GetItem(CollectibleType : Int)
```

- `CollectibleType` : Integer - Item ID

- `Return` : Table -
  
  - `Damage` : Float or Function(EntitiePlayer)[ Return : Float ] or 1
  
  - `Tears` : Float or Function(EntitiePlayer)[ Return : Float ] or 1
  
  - `Speed` : Float or Function(EntitiePlayer)[ Return : Float ] or 1
  
  - `Range` : Float or Function(EntitiePlayer)[ Return : Float ] or 1
  
  - `ShotSpeed` : Float or Function(EntitiePlayer)[ Return : Float ] or 1
  
  - `Luck` : Float or Function(EntitiePlayer)[ Return : Float ] or 1

### Example

```lua
local Mod = RegisterMod("YourMod", 1)

function Mod:DoCache(player, cacheflag)
    -- prints all Heamolacria multipliers
    for StatType, Multiplier in pairs(MultiplierManager:GetItem(CollectibleType.COLLECTIBLE_HAEMOLACRIA)) do
        local printMult = 0
        if type(Multiplier) == "function" then
            printMult = Multiplier(_, player)
        else
            printMult = Multiplier
        end
        print(StatType .. ": " .. tostring(printMult))
    end
end
Mod:AddCallback(ModCallbacks.MC_EVALUATE_CACHE, Mod.DoCache)
```

## GetTrinket

```lua
function MultiplierManager:GetTrinket(TrinketType : Int)
```

- `TrinketType` : Integer - Trinket ID

- `Return` : Table -
  
  - `Damage` : Float or Function(EntitiePlayer)[ Return : Float ] or 1
  
  - `Tears` : Float or Function(EntitiePlayer)[ Return : Float ] or 1
  
  - `Speed` : Float or Function(EntitiePlayer)[ Return : Float ] or 1
  
  - `Range` : Float or Function(EntitiePlayer)[ Return : Float ] or 1
  
  - `ShotSpeed` : Float or Function(EntitiePlayer)[ Return : Float ] or 1
  
  - `Luck` : Float or Function(EntitiePlayer)[ Return : Float ] or 1

### Example

```lua
local Mod = RegisterMod("YourMod", 1)

function Mod:DoCache(player, cacheflag)
    -- prints all Cracked Crown multipliers
    for StatType, Multiplier in pairs(MultiplierManager:GetTrinket(TrinektType.TRINKET_CRACKED_CROWN)) do
        local printMult = 0
        if type(Multiplier) == "function" then
            printMult = Multiplier(_, player)
        else
            printMult = Multiplier
        end
        print(StatType .. ": " .. tostring(printMult))
    end
end
Mod:AddCallback(ModCallbacks.MC_EVALUATE_CACHE, Mod.DoCache)
```

## GetPlayer

```lua
function MultiplierManager:GetPlayer(PlayerType : Int)
```

- `PlayerType` : Integer - Player ID

- `Return` : Table -
  
  - `Damage` : Float or Function(EntitiePlayer)[ Return : Float ] or 1
  
  - `Tears` : Float or Function(EntitiePlayer)[ Return : Float ] or 1
  
  - `Speed` : Float or Function(EntitiePlayer)[ Return : Float ] or 1
  
  - `Range` : Float or Function(EntitiePlayer)[ Return : Float ] or 1
  
  - `ShotSpeed` : Float or Function(EntitiePlayer)[ Return : Float ] or 1
  
  - `Luck` : Float or Function(EntitiePlayer)[ Return : Float ] or 1

### Example

```lua
local Mod = RegisterMod("YourMod", 1)

function Mod:DoCache(player, cacheflag)
    if player:GetPlayerType() ~= PlayerType.PLAYER_ISAAC then return end
    -- prints isaac damage multiplier
    print(MultiplierManager:GetPlayer(PlayerType.PLAYER_ISAAC).Damage)
end
Mod:AddCallback(ModCallbacks.MC_EVALUATE_CACHE, Mod.DoCache)
```

```lua
local Mod = RegisterMod("YourMod", 1)

function Mod:DoCache(player, cacheflag)
    if player:GetPlayerType() ~= PlayerType.PLAYER_EVE_B then return end
    -- prints all tainted eves multipliers
    for StatType, Multiplier in pairs(MultiplierManager:GetPlayer(PlayerType.PLAYER_EVE_B)) do
        local printMult = 0
        if type(Multiplier) == "function" then
            printMult = Multiplier(_, player)
        else
            printMult = Multiplier
        end
        print(StatType .. ": " .. tostring(printMult))
    end
end
Mod:AddCallback(ModCallbacks.MC_EVALUATE_CACHE, Mod.DoCache)
```

## GetCrackedCrownMultiplier

```lua
function MultiplierManager:GetCrackedCrown(EntityPlayer : userdata)
```

- `EntityPlayer` : userdata

- `Return` : Float

### Example

```lua
local Mod = RegisterMod("YourMod", 1)

function Mod:DoChache(player, cacheflag)
    -- print the player Cracked Crown multiplier
    print(MultiplierManager:GetCrackedCrown(player))
end
Mod:AddCallback(ModCallbacks.MC_EVALUATE_CACHE, Mod.DoCache)
```

## CanGiveCrackedCrowMult

```lua
function MultiplierManager:CanGiveCrackedCrowMult(EntityPlayer : userdata, StatType : string)
```

- `EntityPlayer` : userdata

- `StatType` : String - Stat type (damage, tears, range, etc)

- `Return` : Boolean

### Example

```lua
local Mod = RegisterMod("YourMod", 1)

function Mod:DoChache(player, cacheflag)
    -- print if can give Cracked Crown multiplier to the player damage
    print(MultiplierManager:CanGiveCrackedCrowMult(player, "damage"))
end
Mod:AddCallback(ModCallbacks.MC_EVALUATE_CACHE, Mod.DoCache)
```

## GetPlayerDamage

```lua
function MultiplierManager:GetPlayerDamage(EntityPlayer : userdata, IsBaseStats : boolean)
```

- `EntityPlayer` : userdata

- `IsBaseStats` : Boolean - Just to know if is applying to the base stats - Default False

- `Return` : Float

### Example

```lua
local Mod = RegisterMod("YourMod", 1)

function Mod:DoChache(player, cacheflag)
    -- prints the player total damage multiplier
    print(MultiplierManager:GetPlayerDamage(player))
    -- prints the player total damage multiplier without the Cracked Crown multiplier
    print(MultiplierManager:GetPlayerDamage(player, true))
end
Mod:AddCallback(ModCallbacks.MC_EVALUATE_CACHE, Mod.DoCache)
```

## GetPlayerTears

```lua
function MultiplierManager:GetPlayerTears(EntityPlayer : userdata, IsBaseStats : boolean)
```

- `EntityPlayer` : userdata

- `IsBaseStats` : Boolean - Just to know if is applying to the base stats - Default False

- `Return` : Float

### Example

```lua
local Mod = RegisterMod("YourMod", 1)

function Mod:DoCache(player, cacheflag)
    -- prints the player total tear multiplier
    print(MultiplierManager:GetPlayerTears(player))
    -- prints the player total tear multiplier without the Cracked Crown multiplier
    print(MultiplierManager:GetPlayerTears(player, true))
end
Mod:AddCallback(ModCallbacks.MC_EVALUATE_CACHE, Mod.DoCache)
```

## GetPlayerSpeed

```lua
function MultiplierManager:GetPlayerSpeed(EntityPlayer : userdata, IsBaseStats : boolean)
```

- `EntityPlayer` : userdata

- `IsBaseStats` : Boolean - Just to know if is applying to the base stats - Default False

- `Return` : Float

### Example

```lua
local Mod = RegisterMod("YourMod", 1)

function Mod:DoCache(player, cacheflag)
    -- prints the player total speed multiplier
    print(MultiplierManager:GetPlayerSpeed(player))
    -- prints the player total speed multiplier without the Cracked Crown multiplier
    print(MultiplierManager:GetPlayerSpeed(player, true))
end
Mod:AddCallback(ModCallbacks.MC_EVALUATE_CACHE, Mod.DoCache)
```

## GetPlayerRange

```lua
function MultiplierManager:GetPlayerRange(EntityPlayer : userdata, IsBaseStats : boolean)
```

- `EntityPlayer` : userdata

- `IsBaseStats` : Boolean - Just to know if is applying to the base stats - Default False

- `Return` : Float

### Example

```lua
local Mod = RegisterMod("YourMod", 1)

function Mod:DoCache(player, cacheflag)
    -- prints the player total range multiplier
    print(MultiplierManager:GetPlayerRange(player))
    -- prints the player total range multiplier without the Cracked Crown multiplier
    print(MultiplierManager:GetPlayerRange(player, true))
end
Mod:AddCallback(ModCallbacks.MC_EVALUATE_CACHE, Mod.DoCache)
```

## GetPlayerShotSpeed

```lua
function MultiplierManager:GetPlayerShotSpeed(EntityPlayer : userdata, IsBaseStats : boolean)
```

- `EntityPlayer` : userdata

- `IsBaseStats` : Boolean - Just to know if is applying to the base stats - Default False

- `Return` : Float

### Example

```lua
local Mod = RegisterMod("YourMod", 1)

function Mod:DoCache(player, cacheflag)
    -- prints the player total shotspeed multiplier
    print(MultiplierManager:GetPlayerShotSpeed(player))
    -- prints the player total shotspeed multiplier without the Cracked Crown multiplier
    print(MultiplierManager:GetPlayerShotSpeed(player, true))
end
Mod:AddCallback(ModCallbacks.MC_EVALUATE_CACHE, Mod.DoCache)
```

## GetPlayerLuck

```lua
function MultiplierManager:GetPlayerLuck(EntityPlayer : userdata, IsBaseStats : boolean)
```

- `EntityPlayer` : userdata

- `IsBaseStats` : Boolean - Just to know if is applying to the base stats - Default False

- `Return` : Float

In the game there is no object or trinket that multiplies luck, but added just in case there is one in the future

### Example

```lua
local Mod = RegisterMod("YourMod", 1)

function Mod:DoCache(player, cacheflag)
    -- print the player luck multiplier
    print(MultiplierManager:GetPlayerLuck(player))
end
Mod:AddCallback(ModCallbacks.MC_EVALUATE_CACHE, Mod.DoCache)
```
