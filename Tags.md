# Formatting Tags
### Colors

| Tag |
| --- |
| aqua |
| black |
| blue |
| darkaqua |
| darkblue |
| darkgray |
| darkgreen |
| darkpurple |
| darkred |
| gold |
| gray |
| green |
| lightpurple |
| red |
| white |
| yellow |

### Styles

| Tag | Description |
| --- | ---- |
| bold | |
| italic | |
| magic | Displays as scrambled text |
| strike | |
| underline | |
| reset | Resets to default formatting (White text, no extra formatting) |

# Time Tags

| Tag | Description |
| --- | ----- |
| day | Shows the current day number (will be scrambled if Require Items is true and a clock is not in your inventory) |
| mctime | Shows the current in-game time (will be scrambled if Require Items is true and a clock is not in your inventory) |
| rltime | Shows the current real life time |

# World Tags

| Tag | Description |
| --- | ----- |
| biome | Shows the localized biome name |
| rawbiome | Shows the unlocalized biome name |
| light | Shows the current light level (interpolated from multiple values) |
| skylight | Shows the light level from the sky |
| blocklight | Shows the light level from blocks (e.g. torches) |
| daytime | Returns true if it is currently considered daytime (between sunrise and sunset and is not a thunderstorm) |
| nighttime | Returns the opposite of daytime |
| structure | Returns the current structure (if exists) |
| dimension | Returns the current dimension |
| slimechunk | Returns true if the current chunk can spawn slimes |
| moonphase | Returns the name of the current moon phase |
| moonphasenum | Returns the ordinal of the current moon phase <br> (0 - Full, 1 - Waning Gibbous, 2 - Third Quarter, 3 - Waning Crescent, 4 - New, 5 - Waxing Crescent, 6 - First Quarter, 7 Waxing Gibbous) |
| raining | Returns true if it is currently raining |
| thundering | Returns true if it is currently a thunderstorm |

# Player Tags

| Tag | Description |
| --- | ----- |
| fullposition | Returns your full position in the format `[x, y, z]` (will be scrambled if Require Items is true and a compass is not in your inventory) |
| pos_x | Returns the X value of your position (will show a random number if Require Items is true and a compass is not in your inventory) |
| pos_y | Returns the Y value of your position (will show a random number if Require Items is true and a compass is not in your inventory) |
| pos_z | Returns the Z value of your position (will show a random number if Require Items is true and a compass is not in your inventory) |
| bed_distance | Returns the distance to your bed (will show -1 if Require Items is true and a compass is not in your inventory) |
| heading | Returns the rough direction you are facing |
| awake_days | Returns the number of days since you last slept |

# Equipment Tags

| Tag | Parameters | Description |
| --- | ----- | ----- |
| mainhand_damage | | Returns the damage level on the item in your main hand (`(##/##)` for damageable items, `--` for an empty hand, `#x` for stackable items) |
| mainhand_damage_formatted | | Returns the damage level as above but with colors |
| mainhand_name | | Returns the name of the item in your main hand |
| offhand_damage | | Returns the damage level on the item in your off hand (`(##/##)` for damageable items, `--` for an empty hand, `#x` for stackable items) |
| offhand_damage_formatted | | Returns the damage level as above but with colors |
| offhand_name | | Returns the name of the item in your off hand |
| armor | armor type, value type | armor types: `boots`, `legs`, `chest`, `head` - value types: `damage`, `damage_formatted`, `name` |
| curio | curio type, slot, value type | curio type is the name of the slot type, slot is the number of the slot type, value type as above <br> (ex. `${curio:ring:0:name}` would display the name of the item in the first ring slot in your curios inventory) |

# Target Tags

| Tag | Description |
| --- | ----- |
| targetname | Returns the name of the block or entity you are looking at |
| targetowner | Returns the name of the owner of the entity you are looking at |

# Function Tags

| Tag | Parameters | Description |
| --- | ----- | ----- |
| translate | resource name | Returns the translated resource name |
| lt | value 1, value 2, true response, false response | Compares if value 1 is less than value 2 and returns the corresponding response |
| le | value 1, value 2, true response, false response | Compares if value 1 is less than or equal to value 2 and returns the corresponding response
| gt | value 1, value 2, true response, false response | Compares if value 1 is greater than value 2 and returns the corresponding response |
| ge | value 1, value 2, true response, false response | Compares if value 1 is greater than or equal to value 2 and returns the corresponding response |
| eq | value 1, value 2, true response, false response | Compares if value 1 is equal to value 2 and returns the corresponding response |
| ne | value 1, value 2, true response, false response | Compares if value 1 is not equal to value 2 and returns the corresponding response |
| exists | value, response | if value exists returns the response, otherwise returns empty string |