Changelog: 14/06/26 - added new calls (supports new paid cheats/menus)

# Additional Modern / Private Menu Trigger Lists

---

# Common Admin Menu Abuse

```lua
"EasyAdmin:kickPlayer"
"EasyAdmin:banPlayer"
"EasyAdmin:TeleportPlayer"
"EasyAdmin:addMoney"
"EasyAdmin:giveCash"
"EasyAdmin:giveWeapon"
"EasyAdmin:giveItem"
"EasyAdmin:SetPermissions"
"vMenu:Admin"
"vMenu:Teleport"
"vMenu:SpawnVehicle"
"vMenu:GiveWeapon"
"BadgerTools:GiveMoney"
"BadgerTools:Teleport"
"txAdmin:events:healedPlayer"
"txAdmin:events:announcement"
```

---

# Garage / Vehicle Ownership Abuse

```lua
"garage:addVehicle"
"garage:storeVehicle"
"garage:takeOutVehicle"
"garage:spawnVehicle"
"garage:setOwned"
"vehiclekeys:give"
"vehiclekeys:addKey"
"vehiclekeys:setOwner"
"vehicle:transferOwnership"
"vehicle:setOwned"
"vehicle:sell"
"owned_vehicles:set"
"owned_vehicles:add"
```

---

# Housing / Property Abuse

```lua
"housing:buyHouse"
"housing:sellHouse"
"housing:addKey"
"housing:removeKey"
"housing:enterHouse"
"housing:setOwned"
"qb-houses:server:buyHouse"
"qb-houses:server:addNewHouse"
"qb-apartments:server:createApartment"
"esx_property:buyProperty"
"property:setOwner"
"property:addOwner"
```

---

# Drug / Economy Abuse

```lua
"drugdealer:sell"
"drugdealer:buy"
"drugs:sell"
"drugs:process"
"drugs:harvest"
"drugs:package"
"launder:money"
"moneywash:start"
"moneywash:process"
"blackmoney:deposit"
"blackmoney:withdraw"
"crypto:exchange"
"crypto:sell"
"crypto:buy"
```

---

# Job Reward Abuse

```lua
"job:reward"
"job:payment"
"job:salary"
"job:bonus"
"trucker:reward"
"fishing:reward"
"mining:reward"
"delivery:reward"
"garbage:reward"
"taxi:reward"
"busdriver:reward"
"mechanic:payment"
"police:reward"
"ems:reward"
```

---

# Banking Abuse Variants

```lua
"banking:deposit"
"banking:withdraw"
"banking:transfer"
"bank:addMoney"
"bank:removeMoney"
"bank:setBalance"
"bank:updateBalance"
"atm:deposit"
"atm:withdraw"
"wallet:addMoney"
"wallet:removeMoney"
"cash:add"
"cash:remove"
"finance:deposit"
"finance:withdraw"
```

---

# Inventory Abuse Variants

```lua
"inventory:addItem"
"inventory:removeItem"
"inventory:giveItem"
"inventory:dropItem"
"inventory:pickupItem"
"inventory:setItem"
"inventory:updateItem"
"inventory:open"
"inventory:stash"
"inventory:save"
"inventory:moveItem"
"inventory:transferItem"
```

---

# Weapon Shop Abuse

```lua
"weaponshop:buyWeapon"
"weaponshop:purchaseWeapon"
"weapons:addWeapon"
"weapons:giveWeapon"
"weapons:removeWeapon"
"weapons:addAmmo"
"weapons:setAmmo"
"ammo:add"
"ammo:set"
"loadout:set"
"loadout:addWeapon"
```

---

# Clothing / Character Abuse

```lua
"skin:save"
"skin:set"
"skin:update"
"character:create"
"character:delete"
"character:update"
"identity:set"
"identity:update"
"clothing:buy"
"clothing:save"
"tattoo:save"
"tattoo:add"
"barber:save"
"appearance:set"
```

---

# Medical / Revive Abuse

```lua
"ambulance:revive"
"ambulance:heal"
"ems:revive"
"ems:heal"
"hospital:heal"
"hospital:revive"
"medic:heal"
"medic:revive"
"revivePlayer"
"healPlayer"
"selfRevive"
"selfHeal"
```

---

# Jail / Police Abuse

```lua
"police:cuff"
"police:uncuff"
"police:escort"
"police:drag"
"police:jail"
"police:unjail"
"police:fine"
"police:billing"
"jail:send"
"jail:release"
"prison:send"
"prison:release"
"mdt:update"
"dispatch:alert"
```

---

# Teleport Abuse Variants

```lua
"teleport"
"teleport:player"
"teleport:coords"
"teleport:waypoint"
"admin:teleport"
"staff:teleport"
"tp:marker"
"tp:coords"
"bringPlayer"
"gotoPlayer"
"summonPlayer"
```

---

# Economy Reward Abuse

```lua
"giveMoney"
"addMoney"
"setMoney"
"removeMoney"
"addCash"
"removeCash"
"addBank"
"setBank"
"payPlayer"
"rewardPlayer"
"salary:pay"
"bonus:pay"
"dailyReward"
"claimReward"
```

---

# Anti-Cheat Disable Attempts

```lua
"anticheat:disable"
"anticheat:stop"
"ac:disable"
"ac:unload"
"HCheat:TempDisableDetection"
"DestroyAC"
"disableDetection"
"stopDetection"
"guard:disable"
"guard:stop"
"resource:disable"
```

---

# Executor Common Test Events

```lua
"test:event"
"test:money"
"inject:test"
"lua:inject"
"exec:test"
"executor:test"
"cheat:test"
"menu:test"
"debug:event"
"bypass:test"
```

---

# Common Menu Names Seen In Executors

```lua
"Lynx8"
"HamMafia"
"Brutan"
"Eulen"
"RedEngine"
"HX"
"FendinX"
"Wave"
"Absolute"
"Falcon"
"Tiago"
"Lux"
"Desudo"
"Executor"
"CheatMenu"
"LuaMenu"
```

---

# Suspicious Generic Event Names

```lua
"givecash"
"givemoney"
"addmoney"
"setmoney"
"spawncar"
"spawnvehicle"
"spawnweapon"
"giveweapon"
"giveammo"
"giveitem"
"additem"
"setjob"
"setgroup"
"setpermission"
"setrank"
"setadmin"
"adminmenu"
"noclip"
"godmode"
"invisible"
"spectate"
"freecam"
"revive"
"heal"
```

---

# Common Native Abuse Calls

```lua
SetEntityCoords
SetEntityCoordsNoOffset
SetEntityVisible
SetEntityInvincible
FreezeEntityPosition
SetEntityCollision
NetworkSetInSpectatorMode
TaskWarpPedIntoVehicle
GiveWeaponToPed
RemoveAllPedWeapons
SetPedAmmo
SetPedInfiniteAmmo
ShootSingleBulletBetweenCoords
ApplyForceToEntity
ClearPedTasksImmediately
SetVehicleFixed
SetVehicleEngineHealth
SetVehicleDoorsLocked
SetVehicleNumberPlateText
DeleteEntity
DeleteVehicle
DeletePed
```

---

# Event Brute Force Patterns

```lua
TriggerServerEvent
TriggerLatentServerEvent
RegisterNetEvent
AddEventHandler
ExecuteCommand
RegisterCommand
Citizen.InvokeNative
InvokeNative
load
loadstring
assert
RunCode
RunString
```

---

# Frequently Targeted Resources

```lua
es_extended
qb-core
vrp
ox_inventory
ox_target
ox_lib
ox_doorlock
ox_fuel
qs-inventory
qs-smartphone
qs-housing
screenshot-basic
EasyAdmin
txAdmin
vMenu
BadgerTools
esx_policejob
esx_ambulancejob
qb-policejob
qb-ambulancejob
qb-management
qb-banking
```

---

# Generic Dangerous Keywords

```lua
money
cash
bank
wallet
reward
salary
bonus
item
inventory
weapon
ammo
garage
vehicle
spawn
revive
heal
job
group
admin
permission
rank
teleport
tp
spectate
freecam
godmode
invisible
noclip
resource
inject
executor
```
