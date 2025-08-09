The mod allows any mod or mission maker to add their own effects. For mod makers, I am recommending making compat mods.

## Config

In order to add an effect, you simply need to append the class named `dirt_textures_man` within the root of the config tree, or the root of your description.ext.

Example:

```cpp
// both the same for mod or mission!
class dirt_textures_man {
    class myEffect { // class name must be unique! Best use a prefix
        textures[] = {"path to texture"}; // Array format! Multiple textures possible! Needs absolute path for mods and mission root relative path for missions!
        function = "prefix_fnc_myCoolFunction"; // function name, whis is called to increase or decrease the effect
        condition = "_this isKindOf 'CAManBase'"; // expression or function name, returns boolean if should be applied
        affectBackpack = 1; // should the effect be on the backpack as well?
        conditionRefresh = 60; // time in seconds when the condition should be checked. Higher values for condition that change rarely, lower for conditions that change more often
    };
};
```

## Incremental Function

The `function` variable in the config references the name of a function that exists with the `missionNamespace`. It is used to increase or reduce the effect on the texture.

**The function must return a number!** 1 for no effect, and 0 for full effect. This is based on `ctrlSetFade` in case you are wondering why.

This function receives 2 params: `_unit` and `_curValue` \
`_unit` is the object that is currently being checked \
`_curValue` is a number value between 0 and 1. The current value of the effect.

## Condition

The condition is used to check if an effect should get updated or not. It can be either a valid SQF expression or a name of a function which exists in the `missionNamespace`.

If the value is left empty, it will default to the expression `true`.

The unit is given into the expression/function as variable named `_this`.
