List of custom building type in this plugin.

## Usage In the CWX
```
"{amp}"
{
    "name"    "amp test"
    "defindex"        "737"
    "item_class"    "tf_weapon_pda_engineer_build"

    "used_by_classes"
    {
        "engineer"    "pda"
    }

    "keep_static_attrs"            "2"

    "attributes_game"
    {
    }

    "attributes_custom"
    {
        "custom dispenser type"    "build amplifier"
    }
}
```

## `build amplifier`
- Provided by `amp_rewrite.smx`.
- Give mini-crit to all patient.
- Remove the condition when patient isn't healed by dispenser.
- If you got mini-crit from other resource, dispenser will not remove mini-crit to you.
- Can be applied to Dispenser.
### Dependency
- [TF2Utils](https://github.com/nosoop/SM-TFUtils)

## `build speed pad`
- Provided by `speedpad.smx`.
- Convert Teleporter to Speed Pad.
- Give speed boost to Speed Pad user.
- Can be applied to Teleporter.
### Dependency
- [tf2attributes](https://github.com/FlaminSarge/tf2attributes)
- [stocksoup(compile only)](https://github.com/nosoop/stocksoup)
### Recommend
- [TF2-Hidden-Attributes](https://github.com/rafradek/TF2-Hidden-Attributes)