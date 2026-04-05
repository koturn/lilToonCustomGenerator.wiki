## Property types / Variable types

List of variable types available for each property type.

| No. | Variable type＼Property Type | Float | Int | Range | Vector | Color | 2D | 3D | Cube |
|-|-|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 1 | float | ○ | | ○ | | | | | |
| 2 | float2 | | | | ○ | | | | |
| 3 | float3 | | | | ○ | ○ | | | |
| 4 | float4 | | | | ○ | ○ | | | |
| 5 | half | ○ | | ○ | | | | | |
| 6 | half2 | | | | ○ | | | | |
| 7 | half3 | | | | ○ | ○ | | | |
| 8 | half4 | | | | ○ | ○ | | | |
| 9 | fixed | ○ | | ○ | | | | | |
| 10 | fixed2 | | | | ○ | | | | |
| 11 | fixed3 | | | | ○ | ○ | | | |
| 12 | fixed4 | | | | ○ | ○ | | | |
| 13 | bool | | ○ | | | | | | |
| 14 | lilBool | | ○ | | | | | | |
| 15 | int | | ○ | ○ | | | | | |
| 16 | int2 | | | | ○ | | | | |
| 17 | int3 | | | | ○ | | | | |
| 18 | int4 | | | | ○ | | | | |
| 19 | uint | | ○ | ○ | | | | | |
| 20 | uint2 | | | | ○ | | | | |
| 21 | uint3 | | | | ○ | | | | |
| 22 | uint4 | | | | ○ | | | | |
| 23 | Texture2D | | | | | | ○ | | |
| 24 | Texture2DArray | | | | | | ○ | | |
| 25 | Texture3D | | | | | | | ○ | |
| 26 | TextureCube | | | | | | | | ○ |

## Property types / Drawers

List of drawers available for each property type.

| No. | Drawer | Float | Int | Range | Vector | Color | 2D | 3D | Cube | Argument Required? | Arg. examble 1 | Arg. examble 2 |
|-|-|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|-|-|
| 1 | Toggle | △ | ○ | | | | | | | △ | `_FOO_ON` | |
| 2 | ToggleOff | △ | ○ | | | | | | | △ | `_FOO_OFF` | |
| 3 | PowerSlider | | | ○ | | | | | | ○ | `2.5` | |
| 4 | IntRange | | | ○ | | | | | | | | |
| 5 | KeywordEnum | △ | ○ | | | | | | | ○ | `Foo, Bar, Baz` | |
| 6 | Enum | △ | ○ | | | | | | | ○ | `Foo, 1, Bar, 2, Baz, 3` | `UnityEngine.Rendering.CullMode` |
| 7 | Gamma | ○ | △ | | ○ | | | | | | | |
| 8 | HDR | | | | | ○ | | | | | | |
| 9 | NoScaleOffset | | | | | | ○ | ○ | ○ | | | |
| 10 | Normal | | | | | | ○ | ○ | ○ | | | |
| 11 | lilHDR | | | | | ○ | | | | | | |
| 12 | lilToggle | △ | ○ | | | | | | | | | |
| 13 | lilToggleLeft | △ | ○ | | | | | | | | | |
| 14 | lilAngle | ○ | △ | | | | | | | | | |
| 15 | lilLOD | ○ | △ | | | | | | | | | |
| 16 | lilBlink | | | | ○ | | | | | | | |
| 17 | lilVec2R | | | | ○ | | | | | | | |
| 18 | lilVec2 | | | | ○ | | | | | | | |
| 19 | lilVec3 | | | | ○ | | | | | | | |
| 20 | lilVec3Float | | | | ○ | | | | | | | |
| 21 | lilHSVG | | | | ○ | | | | | | `sHSVGs` | |
| 22 | lilUVAnim | | | | ○ | | | | | | `sScrollRotates` | |
| 23 | lilDecalAnim | | | | ○ | | | | | | `sDecalAnimations` | |
| 24 | lilDecalSub | | | | ○ | | | | | | `sDecalSubParams` | |
| 25 | lilEnum | △ | ○ | | | | | | | | `UV Mode\|UV0\|UV1\|UV2\|UV3\|MatCap` | `sCullModes` |
| 26 | lilEnumLabel | △ | ○ | | | | | | | | `sAlphaMaskModes` | |
| 27 | lilColorMask | △ | ○ | | | | | | | | | |
| 28 | lil3Param | | | | ○ | | | | | | | |
| 29 | lilFF | | | | ○ | | | | | ○ | `3rd Scale\|3rd Offset` | |
| 30 | lilFFFF | | | | ○ | | | | | ○ | `1st Scale\|1st Offset\|2nd Scale\|2nd Offset` | |
| 31 | lilFFFB | | | | ○ | | | | | ○ | `sDistanceFadeSettings` | |
| 32 | lilFRFR | | | | ○ | | | | | ○ | `Strength\|Blink Strength\|Blink Speed\|Blink Threshold` | |
| 33 | lilVec3BDrawer | | | | ○ | | | | | ○ | `sLightDirectionOverrides` | |
| 34 | lilALUVParams | | | | ○ | | | | | ○ | `Scale\|Offset\|sAngle\|Band\|Bass\|Low Mid\|High Mid\|Treble` | |
| 35 | lilALLocal | | | | ○ | | | | | ○ | `sAudioLinkLocalMapParams` | |
| 36 | lilDissolve | | | | ○ | | | | | ○ | `sDissolveParams` | |
| 37 | lilDissolveP | | | | ○ | | | | | ○ | `Dissolve Position` | |
| 38 | lilOLWidth | | | ○ | | | | | | ○ | `Width` | |
| 39 | lilGlitParam1 | | | | | | | | | ○ | `Tiling\|Particle Size\|Contrast` | |
| 40 | lilGlitParam2 | | | | | | | | | ○ | `sGlitterParams2` | |

## Obtain lilToon Property Names

Execute following command.

```shell
cd $(git rev-parse --show-toplevel)/Assets/lilToon/CustomShaderResources)
grep -nr ',\s*\(Float\|Int\|Range\|Vector\|Color\|2D\(Array\)\?\|Cube\|3D\)\s*)' | sed -E 's/^.+(\b_[a-zA-Z0-9_]+\b)[[:space:]]*\(.+$/\1/' | sort | uniq > /tmp/props.txt
```

## Obtain lilToon v2f member Names

Execute following command.

```shell
cd $(git rev-parse --show-toplevel)/Assets/lilToon/Shader/Includes/
grep -r '\bLIL_CUSTOM_V2F_MEMBER' | cut -d ':' -f 1 | sort | uniq | xargs -i{} awk -v "fname={}" 'BEGIN { printf("// %s -->\n", fname); } /struct v2f.*/ { in_struct = 1; } in_struct && /^ *} *;$/ { in_struct = 0; print $0; } in_struct { print $0; } END { printf("// %s <--\n", fname); }' {}
```
