## GetItemMultipliers

```lua
function MultiplierManager:GetItemMultipliers(CollectibleType : Int)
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
    for StatType, Multiplier in pairs(MultiplierManager:GetItemMultipliers(CollectibleType.COLLECTIBLE_HAEMOLACRIA)) do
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

## GetTrinketMultipliers

```lua
function MultiplierManager:GetTrinketMultipliers(TrinketType : Int)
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
    for StatType, Multiplier in pairs(MultiplierManager:GetTrinketMultipliers(TrinektType.TRINKET_CRACKED_CROWN)) do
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

## GetPlayerMultipliers

```lua
function MultiplierManager:GetPlayerMultipliers(PlayerType : Int)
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
    print(MultiplierManager:GetPlayerMultipliers(PlayerType.PLAYER_ISAAC).Damage)
end
Mod:AddCallback(ModCallbacks.MC_EVALUATE_CACHE, Mod.DoCache)
```

```lua
local Mod = RegisterMod("YourMod", 1)

function Mod:DoCache(player, cacheflag)
    if player:GetPlayerType() ~= PlayerType.PLAYER_EVE_B then return end
    -- prints all tainted eves multipliers
    for StatType, Multiplier in pairs(MultiplierManager:GetPlayerMultipliers(PlayerType.PLAYER_EVE_B)) do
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
function MultiplierManager:GetCrackedCrownMultiplier(EntityPlayer : userdata)
```

- `EntityPlayer` : userdata

- `Return` : Float

### Example

```lua
local Mod = RegisterMod("YourMod", 1)

function Mod:DoChache(player, cacheflag)
    -- print the player Cracked Crown multiplier
    print(MultiplierManager:GetCrackedCrownMultiplier(player))
end
Mod:AddCallback(ModCallbacks.MC_EVALUATE_CACHE, Mod.DoCache)
```

## GetDamageMultiplier

```lua
function MultiplierManager:GetDamageMultiplier(EntityPlayer : userdata, IsBaseStats : boolean)
```

- `EntityPlayer` : userdata

- `IsBaseStats` : Boolean - Just to know if is applying to the base stats - Default False

- `Return` : Float

### Example

```lua
local Mod = RegisterMod("YourMod", 1)

function Mod:DoChache(player, cacheflag)
    -- prints the player total damage multiplier
    print(MultiplierManager:GetDamageMultiplier(player))
    -- prints the player total damage multiplier without the Cracked Crown multiplier
    print(MultiplierManager:GetDamageMultiplier(player, true))
end
Mod:AddCallback(ModCallbacks.MC_EVALUATE_CACHE, Mod.DoCache)
```

## GetTearsMultiplier

```lua
function MultiplierManager:GetTearsMultiplier(EntityPlayer : userdata, IsBaseStats : boolean)
```

- `EntityPlayer` : userdata

- `IsBaseStats` : Boolean - Just to know if is applying to the base stats - Default False

- `Return` : Float

### Example

```lua
local Mod = RegisterMod("YourMod", 1)

function Mod:DoCache(player, cacheflag)
    -- prints the player total tear multiplier
    print(MultiplierManager:GetTearsMultiplier(player))
    -- prints the player total tear multiplier without the Cracked Crown multiplier
    print(MultiplierManager:GetTearsMultiplier(player, true))
end
Mod:AddCallback(ModCallbacks.MC_EVALUATE_CACHE, Mod.DoCache)
```

## GetSpeedMultiplier

```lua
function MultiplierManager:GetSpeedMultiplier(EntityPlayer : userdata, IsBaseStats : boolean)
```

- `EntityPlayer` : userdata

- `IsBaseStats` : Boolean - Just to know if is applying to the base stats - Default False

- `Return` : Float

### Example

```lua
local Mod = RegisterMod("YourMod", 1)

function Mod:DoCache(player, cacheflag)
    -- prints the player total speed multiplier
    print(MultiplierManager:GetSpeedMultiplier(player))
    -- prints the player total speed multiplier without the Cracked Crown multiplier
    print(MultiplierManager:GetSpeedMultiplier(player, true))
end
Mod:AddCallback(ModCallbacks.MC_EVALUATE_CACHE, Mod.DoCache)
```

## GetRangeMultiplier

```lua
function MultiplierManager:GetRangeMultiplier(EntityPlayer : userdata, IsBaseStats : boolean)
```

- `EntityPlayer` : userdata

- `IsBaseStats` : Boolean - Just to know if is applying to the base stats - Default False

- `Return` : Float

### Example

```lua
local Mod = RegisterMod("YourMod", 1)

function Mod:DoCache(player, cacheflag)
    -- prints the player total range multiplier
    print(MultiplierManager:GetRangeMultiplier(player))
    -- prints the player total range multiplier without the Cracked Crown multiplier
    print(MultiplierManager:GetRangeMultiplier(player, true))
end
Mod:AddCallback(ModCallbacks.MC_EVALUATE_CACHE, Mod.DoCache)
```

## GetShotSpeedMultiplier

```lua
function MultiplierManager:GetShotSpeedMultiplier(EntityPlayer : userdata, IsBaseStats : boolean)
```

- `EntityPlayer` : userdata

- `IsBaseStats` : Boolean - Just to know if is applying to the base stats - Default False

- `Return` : Float

### Example

```lua
local Mod = RegisterMod("YourMod", 1)

function Mod:DoCache(player, cacheflag)
    -- prints the player total shotspeed multiplier
    print(MultiplierManager:GetShotSpeedMultiplier(player))
    -- prints the player total shotspeed multiplier without the Cracked Crown multiplier
    print(MultiplierManager:GetShotSpeedMultiplier(player, true))
end
Mod:AddCallback(ModCallbacks.MC_EVALUATE_CACHE, Mod.DoCache)
```

## GetLuckMultiplier

```lua
function MultiplierManager:GetLuckMultiplier(EntityPlayer : userdata, IsBaseStats : boolean)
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
    print(MultiplierManager:GetLuckMultiplier(player))
end
Mod:AddCallback(ModCallbacks.MC_EVALUATE_CACHE, Mod.DoCache)
```
