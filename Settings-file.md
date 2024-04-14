### Addons settings:
```
Addons:
  mythicMob: false
```
Turn on/off addons.

### Item settings:
```
item_settings:
  item_chance_drop: 100
```
item_chance_drop -> Item drop chance\
**Do not enter fractional values!**

### Menu Settings:
```
Menu_Settings:
  Sound:
    Add_item: ENTITY_ENDER_EYE_DEATH
    Remove_item: ENTITY_VILLAGER_NO
    Buy_Slot: ENTITY_VILLAGER_TRADE
    Cant_Buy: BLOCK_ANVIL_BREAK
```
[Sound List](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html)


### Slot Settings:
```
slot_settings:
  slot_0:
    prize: 0.0
    type: LVL
  slot_1:
    prize: 2.0
    type: LVL
  slot_2:
    prize: 3.0
    type: LVL
  slot_3:
    prize: 4.0
    type: LVL
  slot_4:
    prize: 5.0
    type: LVL
  slot_5:
    prize: 6.0
    type: LVL
  slot_6:
    prize: 7.0
    type: LVL
  slot_7:
    prize: 8.0
    type: ECO
  slot_8:
    prize: 18.0
    type: ECO
```
slot_%number% -> Slot id (0 - 8)\
prize -> Unlocking cost. If write 0.0 slot is unlock. **Write in duble like: 0.0, 1.0** \
type -> LVL - Unlocking with vanila level, ECO - unlocking with currency

### Default file:
```
# IF LIKE YOU THIS PLUGIN, YOU CAN THIS RATING PLUGIN

Addons:
  mythicMob: false


item_settings:

  # SOUL DROP CHANCE
  # WRITE INT 0 - 100

  item_chance_drop: 100

Menu_Settings:

  # SOUND LIST: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html
  Sound:
    Add_item: ENTITY_ENDER_EYE_DEATH
    Remove_item: ENTITY_VILLAGER_NO
    Buy_Slot: ENTITY_VILLAGER_TRADE
    Cant_Buy: BLOCK_ANVIL_BREAK

slot_settings:

  # SLOT SETTINGS
  # WRITE PRIZE IN DOUBLE LIKE 0.0, 1.0, 2.0, 3.0
  # IF PRIZE IS SET 0.0 PLAYER HAVE DEFAULT UNLOCK SLOT

  # TYPE LIST:
  # LVL - PLAYER LEVEL
  # ECO - NEED VAULT & CURRENCY PLUGIN

  slot_0:
    prize: 0.0
    type: LVL
  slot_1:
    prize: 2.0
    type: LVL
  slot_2:
    prize: 3.0
    type: LVL
  slot_3:
    prize: 4.0
    type: LVL
  slot_4:
    prize: 5.0
    type: LVL
  slot_5:
    prize: 6.0
    type: LVL
  slot_6:
    prize: 7.0
    type: LVL
  slot_7:
    prize: 8.0
    type: ECO
  slot_8:
    prize: 18.0
    type: ECO
```