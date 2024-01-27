## RegisterItemMultipliers

```lua
function MultiplierManager:RegisterItemMultipliers(CollectibleType : Int, Multipliers : table)
```

- ` CollectibleType` : Integer - Item ID

- `Multipliers` : Table -
  
  - `Damage` : Float or Function(EntitiePlayer)[ Return : Float ]
  
  - `Tears` : Float or Function(EntitiePlayer)[ Return : Float ]
  
  - `Speed` : Float or Function(EntitiePlayer)[ Return : Float ]
  
  - `Range` : Float or Function(EntitiePlayer)[ Return : Float ]
  
  - `ShotSpeed` : Float or Function(EntitiePlayer)[ Return : Float ]
  
  - `Luck` : Float or Function(EntitiePlayer)[ Return : Float ]

### Example

```lua
local YourMod = RegisterMod("Your Mod", 1)
local CustomItemId = Isaac.GetItemIdByName("CustomItem")

function YourMod:RangeMult(player)
    -- give x0.6 range multiplier but it isnt in effect if the player has Crickets Body
    if player:GetEffects():HasCollectibleEffect(CollectibleType.COLLECTIBLE_CRICKETS_BODY) then
        return 1
    end
    return 0.6
end

MultiplierManager:RegisterItemMultipliers(CustomItemId, {
    Damage = 1.5,
    Range = YourMod.RangeMult
})
```

## RegisterTrinketMultipliers

```lua
function MultiplierManager:RegisterTrinketMultipliers(TrinketType : Int, Multipliers : table)
```

- `TrinketType` : Integer - Trinket ID

- `Multipliers` : Table -
  
  - `Damage` : Float or Function(EntitiePlayer)[ Return : Float ]
  
  - `Tears` : Float or Function(EntitiePlayer)[ Return : Float ]
  
  - `Speed` : Float or Function(EntitiePlayer)[ Return : Float ]
  
  - `Range` : Float or Function(EntitiePlayer)[ Return : Float ]
  
  - `ShotSpeed` : Float or Function(EntitiePlayer)[ Return : Float ]
  
  - `Luck` : Float or Function(EntitiePlayer)[ Return : Float ]

### Example

```lua
local YourMod = RegisterMod("Your Mod", 1)
local CustomTrinketId = Isaac.GetTrinketIdByName("CustomTrinket")

function YourMod:TearsMult(player)
    -- if the player gives a x1.05 tear multiplier
    return 1 + player:GetTrinketMultiplier(CustomTrinketId) * 0.05
end

MultiplierManager:RegisterTrinketMultipliers(CustomTrinketId, {
    Tears = YourMod.TearsMult,
    ShotSpeed = 0.8
})
```

## RegisterPlayerMultipliers

```lua
function MultiplierManager:RegisterPlayerMultipliers(PlayerType : Int, Multipliers : table)
```

- `PlayerType` : Integer - Player ID

- `Multipliers` : Table -
  
  - `Damage` : Float or Function(EntitiePlayer)[ Return : Float ]
  
  - `Tears` : Float or Function(EntitiePlayer)[ Return : Float ]
  
  - `Speed` : Float or Function(EntitiePlayer)[ Return : Float ]
  
  - `Range` : Float or Function(EntitiePlayer)[ Return : Float ]
  
  - `ShotSpeed` : Float or Function(EntitiePlayer)[ Return : Float ]
  
  - `Luck` : Float or Function(EntitiePlayer)[ Return : Float ]

### Example

```lua
local YourMod = RegisterMod("Your Mod", 1)
local CustomCharacterId = Isaac.GetPlayerTypeByName("CustomCharacter")

function YourMod:TearsMult(player)
    -- if the player has sad onion gives a x1.2 tears multiplier else it gives x0.9 tears multiplier
    if player:HasCollectible(CollectibleType.COLLECTIBLE_SAD_ONION) then
        return 1.2
    end
    return 0.9
end

MultiplierManager:RegisterPlayerMultipliers(CustomCharacterId, {
    Damage = 1.3, 
    Tears = YourMod.TearsMult
})
```