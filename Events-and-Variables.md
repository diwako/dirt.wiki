The mod has some events and variables that mission makers and other mod makers can use.

## Events

This mod raises and consumes CBA events

### dirt_main_adjustValues

Event raised when some event or condition decides to overwrite the opacity values for dynamic textures. This event is registered in `postInit`, thus make sure to raise it only after that. If you are unsure what it means, then only raise this event after the SQF command `time` is larger than 1 to be sure.

Often raised globally

#### Params

`params ["_unit", "_values"];`

```
0: _unit, unit which gets their values adjusted
1: _values, Array of arrays, Example array [[_effectNameFromConfig, _value]]
```

#### Example

Here an example how to set the dirt value of a unit.

```sqf
private _newValueDirt = 0;
["dirt_main_adjustValues", [_unit, [
    ["groundDirt", _newValueDirt],
]]] call CBA_fnc_globalEvent;
```

It is important to know that a value of `0` means the full strength of the texture, while a value of `1` will make the texture invisible. The values are clamped between `0` and `1`. If you are curious why that is, it is because of the SQF command `ctrlSetFade`.

### dirt_main_explosionEH

Event that is raised when any ammunition, including mines, explode. This event is raised from the machine that the explosion is local to! This means if not every machine runs this mod, this EH is not raised on every explosion!

This event is raised globally

#### Params

`params ["_projectile", "_position", "_velocity"];`

```
0: _projectile, projectile object (not always local)
1: _position, PositionASL where the explosion happened
2: _velocity, velocity vector of the projectile
```

### dirt_washed

Event that happens when a unit washed dirt off of them.

This event is always raised locally!

#### Params

`params ["_unit", "_modifier", "_item"]`

```
0: _unit, unit that is washing themselves
1: _modifier, modifier how much dirt is washed away
2: _item, item used to wash, maybe they used gasoline, who knows ;)
```

## Variables

### dirt_ignore

Boolean variable **on a unit** to tell the mod to ignore that unit.

Example:

```sqf
_unit setVariable ["dirt_ignore", true]; // ignore unit
```
