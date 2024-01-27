## ApplyMultipliers

```lua
function MultiplierManager:ApplyMultipliers(AddStat : float, EntityPlayer : userdata, MultiplierType : string)
```

- `AddStat` : Float - Stat that will be added and multiplied to the player stat

- `EntityPlayer` : userdata

- `MultiplierType` : String - Name of the stat (tears, damage, speed, range, shotspeed, luck). You can add "base" to declare that it is a base stat

- `Return` : Float

### Example

```lua
local Mod = RegisterMod("YourMod", 1)

function Mod:DoCache(player, cacheflag)
    if (cacheflag & CacheFlag.CACHE_DAMAGE) == CacheFlag.CACHE_DAMAGE then
        -- Removes 0.5 of damage and it wont be affected by Cracked Crown
        player.Damage = player.Damage - MultiplierManager:ApplyMultipliers(0.5, player, "BaseDamage" )
    elseif (cacheflag & CacheFlag.CACHE_LUCK) == CacheFlag.CACHE_LUCK then
        -- Adds 1 of luck. Cracked Crown by default doesn't affect the luck stat, but you can add the "Base" if you want
        player.Luck = player.Luck + MultiplierManager:ApplyMultipliers(1, player, "Luck")
    end
end
Mod:AddCallback(ModCallbacks.MC_EVALUATE_CACHE, Mod.DoCache)
```

```lua
local Mod = RegisterMod("YourMod", 1)
local CustomItem = Isaac.GetItemIdByName("CustomItemName")

function Mod:DoCache(player, cacheflag)
    if not player:HasCollectible(CustomItem) then return end
    local ItemNum = player:GetCollectibleNum(CustomItem, false)

    if (cacheflag & CacheFlag.CACHE_FIREDELAY) == CacheFlag.CACHE_FIREDELAY then
        local tears = 30.0 / (player.MaxFireDelay + 1)
        -- Add 0.2 and Multiplies by the number of the same item and then applys the items multipliers
        player.MaxFireDelay = 30 / (tears + MultiplierManager:ApplyMultipliers(0.2 * ItemNum, player, "Tears") ) - 1
    elseif (cacheflag & CacheFlag.CACHE_SHOTSPEED) == CacheFlag.CACHE_SHOTSPEED then
        -- Add 0.1 and Multiplies by the number of the same item and then applys the items multipliers
        player.ShotSpeed = player.ShotSpeed + MultiplierManager:ApplyMultipliers(0.1 * ItemNum, player, "ShotSpeed")
    elseif (cacheflag & CacheFlag.CACHE_DAMAGE) == CacheFlag.CACHE_DAMAGE then
        -- Add 1.5 and Multiplies by the number of the same item and then applys the items multipliers
        player.Damage = player.Damage + MultiplierManager:ApplyMultipliers(1.5 * ItemNum, player, "Damage")
    end
    -- Because this stats aren't mark as "base" stats can be affected by Cracked Crown
end
Mod:AddCallback(ModCallbacks.MC_EVALUATE_CACHE, Mod.DoCache)
```