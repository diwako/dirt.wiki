Beginning with version 5.1.0 it is possible to define custom dynamic textures for compatible gear such as uniforms and backpacks.

These custom textures will be **unscaled and not rotated** unlike the default dynamic textures. The reason for this is to allow modders to craft matching dynamic textures for their gear. That is to fine tune where dirt, rain, snow, etc should show up and where it shouldn't.

## Config

In order to use your own custom textures for effects, you only need to specify an array in the uniform's or backpack's config with paths to the textures in the specific dynamic texture types.

The config entry is called **`dirt_customTextures`** and is of type array. It is a nested array which houses arrays of key value pairs. The reason for this is, that under the hood the SQF command [`createHashMapFromArray`](https://community.bistudio.com/wiki/createHashMapFromArray) which requires this syntax.

For backpacks the config entry in `CfgVehicles` should be used. For uniforms it can be either `CfgWeapons` or `CfgVehicles`.

The key value pairs use the class names found in the class `dirt_textures_man` as key.

The value of the pair can be of type string or array.

- A string is a direct reference to the custom dynamic texture
- If an empty path (`""`) is used then the default behavior is used again
  - This will only work if a string as value is used!
- A path to a fully transparent texture will result in there being no visible dynamic texture on the selection
- An array consists of multiple paths to textures.
  - If an array is used it will choose one of the custom textures at random

**Warning!**

Your array count for the values needs to match the gear's number of hiddenSelections! If you configure less it will simply use the default behaviour for the non-existing entries.

Example:

```cpp
class CfgWeapons {
    class Uniform_Base;
    class U_B_CombatUniform_mcam: Uniform_Base {
        dirt_customTextures[] = {
            {
                "precipitationRain", // this is for rain
                {
                    // this is for hiddenSelection index 0
                    {
                        // You are able to use an array in order to randomise which texture is used
                        "path/to/rain_texture1.paa",
                        "path/to/rain_texture2.paa",
                        "path/to/transparent_texture.paa"
                    },

                    // this is for hiddenSelection index 1
                    "path/to/rain_texture1.paa"
                }
            },
            {
                "burn", // this is for fire/burn
                { 
                    // Using a string will result in this texture always being used
                    "path/to/burn_texture.paa", // index 0

                    // empty path means use default behavior of the mod
                    "" // index 1
                }
            }
        };
    };
};
```
