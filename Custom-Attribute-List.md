List of custom attributes in this plugin.

## `custom dispenser type`
* Build Custom type dispenser.
* example:
  - `"custom dispenser type"	"build amplifier"`
* Can be applied to any weapon.

## `custom sentry type`
* Build Custom type sentry gun.
* example:
  - `"custom sentry type"	""`
* Can be applied to any weapon.

## `custom teleporter type`
* Build Custom type sentry gun.
* example:
  - `"custom teleporter type"	"build jump pad"`
* Can be applied to any weapon.

## `custom dispenser model`
* Override Default dispenser's model.
* Attribute value are prefixed model path or full model path. Look example.
* example:
  - `"custom dispenser model"	"models/buildables/mini_dispenser"`
  - `"custom dispenser model"	"models/buildables/mini_dispenser.mdl"`
* Can be applied to any weapon.
* note:
  - If `_lv2.mdl` or `_lv3.mdl` model don't exist, `_lv1.mdl` will be applied.
  - If `_lv2_light.mdl` or `_lv3_light.mdl` model don't exist, `_lv1_light.mdl` will be applied.
```
#define DISPENSER_BLUEPRINT_MODEL  "models/buildables/dispenser_blueprint.mdl"
#define DISPENSER_LV1_LIGHT_MODEL        "models/buildables/dispenser_light.mdl"
#define DISPENSER_LV1_MODEL        "models/buildables/dispenser.mdl"
#define DISPENSER_LV2_LIGHT_MODEL        "models/buildables/dispenser_lvl2_light.mdl"
#define DISPENSER_LV2_MODEL        "models/buildables/dispenser_lvl2.mdl"
#define DISPENSER_LV3_LIGHT_MODEL        "models/buildables/dispenser_lvl3_light.mdl"
#define DISPENSER_LV3_MODEL        "models/buildables/dispenser_lvl3.mdl"
```

## `custom sentry model`
* Override Default sentry gun's model.
* Attribute value is prefixed model path. Look example.
* example:
  - `"custom sentry model"	"models/buildables/test"`
  - `"custom sentry model"	"models/buildables/test.mdl"`
* Can be applied to any weapon.
* note:
```
#define SENTRY_BLUEPRINT_MODEL  "models/buildables/sentry1_blueprint.mdl"
#define SENTRY_LV1_MODEL        "models/buildables/sentry1.mdl"
#define SENTRY_LV1_HEAVY_MODEL        "models/buildables/sentry1_heavy.mdl"
#define SENTRY_LV2_MODEL        "models/buildables/sentry2.mdl"
#define SENTRY_LV2_HEAVY_MODEL        "models/buildables/sentry2_heavy.mdl"
#define SENTRY_LV3_MODEL        "models/buildables/sentry3.mdl"
#define SENTRY_LV3_HEAVY_MODEL        "models/buildables/sentry3_heavy.mdl"
```

## `custom teleporter model`
* Override Default teleporter's model.
* Attribute value is prefixed model path. Look example.
* example:
  - `"custom sentry model" "models/buildables/test"`
* Can be applied to any weapon.
* note:
  - If `_blueprint_enter.mdl` or `_blueprint_exit.mdl` don't exist, `_blueprint.mdl` will be applied.
```
#define TELEPORTER_BLUEPRINT_ENTER_MODEL  "models/buildables/teleporter_blueprint_enter.mdl"
#define TELEPORTER_BLUEPRINT_EXIT_MODEL        "models/buildables/teleporter_blueprint_exit.mdl"
#define TELEPORTER_LIGHT_MODEL        "models/buildables/teleporter_light.mdl"
#define TELEPORTER_MODEL        "models/buildables/teleporter.mdl"
```

## `mod sentry cost`
* Adjust Sentry gun build cost.
* Attribute Value is float number.
* example:
  - `"mod sentry cost" "1.2"`
* Can be applied to any weapon.

## `mod dispenser cost`
* Adjust Dispenser build cost.
* Attribute Value is float number.
* example:
  - `"mod dispenser cost" "0.5"`
* Can be applied to any weapon.

## `override building health`
* Sets building maximum health.
* Attribute Value is a varstring with the following option:
  - `sentry` to allow to set sentry health.
  - `sentry1`, `sentry2`, `sentry3` to set level1, level2, level3 sentry health.
  - `dispenser` to allow to set dispenser health.
  - `dispenser1`, `dispenser2`, `dispenser3` to set level1, level2, level3 dispenser health.
  - `teleporter` to allow to set teleporter health.
  - `teleporter1`, `teleporter2`, `teleporter3` to set level1, level2, level3 teleporter health.
* example:
  - `"override building health"	"sentry=1 sentry1=180 sentry2=230 sentry3=280"`
* Applicable to melee weapons.

## `building upgrade cost`
* Adjust Sentry and Dispenser's upgrade cost. (teleporter can be adjusted by setting "mod teleporter cost".)
* Attribute Value is a varstring with the following option:
  - `sentry` to allow to set sentry upgrade cost.
  - `sentry1`, `sentry2`, `sentry3` to set level1, level2, level3 sentry upgrade cost.
  - `dispenser` to allow to set dispenser upgrade cost.
  - `dispenser1`, `dispenser2`, `dispenser3` to set level1, level2, level3 dispenser upgrade cost.
* example:
  - `"building upgrade cost"	"sentry=1 sentry1=250 sentry2=500 sentry3=750"`
* Applicable to melee weapons.
* note: I tried to hook CBaseObject::GetUpgradeMetalRequired(), but I can't get valid return.

## `engineer dispenser build rate multiplier`
* Multiply Dispenser's build rate.
* Attribute Value is any positive float number except 1.0.
* example:
  - `"engineer dispenser build rate multiplier"	"3.0"`
* Can be applied to any weapon.

## `custom sentry rocket model`
* Override Default Sentry Gun's rocket model.
* Attribute value is model path. Look example.
* example:
  - `"custom sentry rocket model"	"models/buildables/test_sentry3_rockey.mdl"`
* Can be applied to any weapon.

## `dispenser healrate multiplier`
* Multiply Dispenser's healrate.
* Attribute value is any positive float number except 1.0.
* example:
  - `"dispenser healrate multiplier" "0.0"`
* Can be applied to any weapon.
* note:
```
float g_flDispenserHealRates[4] = 
{
	0,
	10.0,
	15.0,
	20.0
};
```