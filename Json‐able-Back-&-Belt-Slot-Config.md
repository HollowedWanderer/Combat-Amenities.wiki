## Disclaimer

The only difference between the back and belt slot config is the file path, the contents remain the same. I will be referring to the config as only the back slot config for brevity but it will still work with the belt slot.

These files can be places inside of mods and/or inside of texture packs, and there should be one file per item.

The names of these files does not have to be the name of the item it changes, it can be whatever you would like it to be.

### File location

For the back slot the Json files should be located in `assets/projectid/backslot_transforms/name_of_json.json`

For the belt slot it is extremely similar with `assets/projectid/beltslot_transforms/name_of_json.json`

### Json Contents

The contents of the Json files are the exact same for the back and belt slot. The format should look something like this using the Minecraft stick as an example:

`stick_transforms.json` - *this file name does not matter*

```json
{
  "item": "minecraft:stick",
  "scale": [1.0, 1.0, 1.0],
  "rotation": [0.0, 0.0, 0.0],
  "translation": [0.0, 0.0, 0.0],
  "mode": "FIXED",
  "sway": 1.0
}
```

The `item` value determines the item changed. It should be formatted as `modid:itemid`

The `scale` value changes the size of the item

The `rotation` value changes the rotations of the item

The `translations` value changes the position of the item

The `mode` value changes the model transformation mode. Here is a full list of all of the modes:
- `NONE`
- `HEAD`
- `GUI`
- `GROUND`
- `FIXED`
- `FIRST_PERSON_RIGHT_HAND`
- `FIRST_PERSON_LEFT_HAND`
- `THIRD_PERSON_RIGHT_HAND`
- `THIRD_PERSON_LEFT_HAND`

The `sway` value changes the amount the item sways while on the slot

### Default Transforms

If you want to change how all items look on a slot by default you can change one or both of the `default.json` files located in both `assets/combatamenities/backslot_transforms/default.json` and `assets/combatamenities/beltslot_transforms/default.json`

Make sure to not change the `item` value or it will break