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
| 29 | lilFF | | | | ○ | | | | | | `3rd Scale\|3rd Offset` | |
| 30 | lilFFFF | | | | ○ | | | | | | `1st Scale\|1st Offset\|2nd Scale\|2nd Offset` | |
| 31 | lilFFFB | | | | ○ | | | | | | `sDistanceFadeSettings` | |
| 32 | lilFRFR | | | | ○ | | | | | | `Strength\|Blink Strength\|Blink Speed\|Blink Threshold` | |
| 33 | lilVec3BDrawer | | | | ○ | | | | | | `sLightDirectionOverrides` | |
| 34 | lilALUVParams | | | | ○ | | | | | | `Scale\|Offset\|sAngle\|Band\|Bass\|Low Mid\|High Mid\|Treble` | |
| 35 | lilALLocal | | | | ○ | | | | | | `sAudioLinkLocalMapParams` | |
| 36 | lilDissolve | | | | ○ | | | | | | `sDissolveParams` | |
| 37 | lilDissolveP | | | | ○ | | | | | | `Dissolve Position` | |
| 38 | lilOLWidth | | | ○ | | | | | | | `Width` | |
| 39 | lilGlitParam1 | | | | | | | | | | `Tiling\|Particle Size\|Contrast` | |
| 40 | lilGlitParam2 | | | | | | | | | | `sGlitterParams2` | |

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

## Shader name mapping table

| No. | `lilShaderManager` メンバ名 | ファイル名 | シェーダー名 | シェーダー名（カスタム） |
|-|-|-|-|-|
| 1 | `lts` | `lts.shader` | `lilToon` | `*LIL_SHADER_NAME*/lilToon` |
| 2 | `ltsc` | `lts_cutout.shader` | `Hidden/lilToonCutout` | `Hidden/*LIL_SHADER_NAME*/Cutout` |
| 3 | `ltst` | `lts_trans.shader` | `Hidden/lilToonTransparent` | `Hidden/*LIL_SHADER_NAME*/Transparent` |
| 4 | `ltsot` | `lts_onetrans.shader` | `Hidden/lilToonOnePassTransparent` | `Hidden/*LIL_SHADER_NAME*/OnePassTransparent` |
| 5 | `ltstt` | `lts_twotrans.shader` | `Hidden/lilToonTwoPassTransparent` | `Hidden/*LIL_SHADER_NAME*/TwoPassTransparent` |
| 6 | `ltso` | `lts_o.shader` | `Hidden/lilToonOutline` | `Hidden/*LIL_SHADER_NAME*/OpaqueOutline` |
| 7 | `ltsco` | `lts_cutout_o.shader` | `Hidden/lilToonCutoutOutline` | `Hidden/*LIL_SHADER_NAME*/CutoutOutline` |
| 8 | `ltsto` | `lts_trans_o.shader` | `Hidden/lilToonTransparentOutline` | `Hidden/*LIL_SHADER_NAME*/TransparentOutline` |
| 9 | `ltsoto` | `lts_onetrans_o.shader` | `Hidden/lilToonOnePassTransparentOutline` | `Hidden/*LIL_SHADER_NAME*/OnePassTransparentOutline` |
| 10 | `ltstto` | `lts_twotrans_o.shader` | `Hidden/lilToonTwoPassTransparentOutline` | `Hidden/*LIL_SHADER_NAME*/TwoPassTransparentOutline` |
| 11 | `ltsoo` | `lts_oo.shader` | `_lil/[Optional] lilToonOutlineOnly` | `*LIL_SHADER_NAME*/[Optional] OutlineOnly/Opaque` |
| 12 | `ltscoo` | `lts_cutout_oo.shader` | `_lil/[Optional] lilToonOutlineOnlyCutout` | `*LIL_SHADER_NAME*/[Optional] OutlineOnly/Cutout` |
| 13 | `ltstoo` | `lts_trans_oo.shader` | `_lil/[Optional] lilToonOutlineOnlyTransparent` | `*LIL_SHADER_NAME*/[Optional] OutlineOnly/Transparent` |
| 14 | `ltstess` | `lts_tess.shader` | `Hidden/lilToonTessellation` | `Hidden/*LIL_SHADER_NAME*/Tessellation/Opaque` |
| 15 | `ltstessc` | `lts_tess_cutout.shader` | `Hidden/lilToonTessellationCutout` | `Hidden/*LIL_SHADER_NAME*/Tessellation/Cutout` |
| 16 | `ltstesst` | `lts_tess_trans.shader` | `Hidden/lilToonTessellationTransparent` | `Hidden/*LIL_SHADER_NAME*/Tessellation/Transparent` |
| 17 | `ltstessot` | `lts_tess_onetrans.shader` | `Hidden/lilToonTessellationOnePassTransparent` | `Hidden/*LIL_SHADER_NAME*/Tessellation/OnePassTransparent` |
| 18 | `ltstesstt` | `lts_tess_twotrans.shader` | `Hidden/lilToonTessellationTwoPassTransparent` | `Hidden/*LIL_SHADER_NAME*/Tessellation/TwoPassTransparent` |
| 19 | `ltstesso` | `lts_tess_o.shader` | `Hidden/lilToonTessellationOutline` | `Hidden/*LIL_SHADER_NAME*/Tessellation/OpaqueOutline` |
| 20 | `ltstessco` | `lts_tess_cutout_o.shader` | `Hidden/lilToonTessellationCutoutOutline` | `Hidden/*LIL_SHADER_NAME*/Tessellation/CutoutOutline` |
| 21 | `ltstessto` | `lts_tess_trans_o.shader` | `Hidden/lilToonTessellationTransparentOutline` | `Hidden/*LIL_SHADER_NAME*/Tessellation/TransparentOutline` |
| 22 | `ltstessoto` | `lts_tess_onetrans_o.shader` | `Hidden/lilToonTessellationOnePassTransparentOutline` | `Hidden/*LIL_SHADER_NAME*/Tessellation/OnePassTransparentOutline` |
| 23 | `ltstesstto` | `lts_tess_twotrans_o.shader` | `Hidden/lilToonTessellationTwoPassTransparentOutline` | `Hidden/*LIL_SHADER_NAME*/Tessellation/TwoPassTransparentOutline` |
| 24 | `ltsl` | `ltsl.shader` | `Hidden/lilToonLite` | `*LIL_SHADER_NAME*/lilToonLite` |
| 25 | `ltslc` | `ltsl_cutout.shader` | `Hidden/lilToonLiteCutout` | `Hidden/*LIL_SHADER_NAME*/Lite/Cutout` |
| 26 | `ltslt` | `ltsl_trans.shader` | `Hidden/lilToonLiteTransparent` | `Hidden/*LIL_SHADER_NAME*/Lite/Transparent` |
| 27 | `ltslot` | `ltsl_onetrans.shader` | `Hidden/lilToonLiteOnePassTransparent` | `Hidden/*LIL_SHADER_NAME*/Lite/OnePassTransparent` |
| 28 | `ltsltt` | `ltsl_twotrans.shader` | `Hidden/lilToonLiteTwoPassTransparent` | `Hidden/*LIL_SHADER_NAME*/Lite/TwoPassTransparent` |
| 29 | `ltslo` | `ltsl_o.shader` | `Hidden/lilToonLiteOutline` | `Hidden/*LIL_SHADER_NAME*/Lite/OpaqueOutline` |
| 30 | `ltslco` | `ltsl_cutout_o.shader` | `Hidden/lilToonLiteCutoutOutline` | `Hidden/*LIL_SHADER_NAME*/Lite/CutoutOutline` |
| 31 | `ltslto` | `ltsl_trans_o.shader` | `Hidden/lilToonLiteTransparentOutline` | `Hidden/*LIL_SHADER_NAME*/Lite/TransparentOutline` |
| 32 | `ltsloto` | `ltsl_onetrans_o.shader` | `Hidden/lilToonLiteOnePassTransparentOutline` | `Hidden/*LIL_SHADER_NAME*/Lite/OnePassTransparentOutline` |
| 33 | `ltsltto` | `ltsl_twotrans_o.shader` | `Hidden/lilToonLiteTwoPassTransparentOutline` | `Hidden/*LIL_SHADER_NAME*/Lite/TwoPassTransparentOutline` |
| 34 | `ltsref` | `lts_ref.shader` | `Hidden/lilToonRefraction` | `Hidden/*LIL_SHADER_NAME*/Refraction` |
| 35 | `ltsrefb` | `lts_ref_blur.shader` | `Hidden/lilToonRefractionBlur` | `Hidden/*LIL_SHADER_NAME*/RefractionBlur` |
| 36 | `ltsfur` | `lts_fur.shader` | `Hidden/lilToonFur` | `Hidden/*LIL_SHADER_NAME*/Fur` |
| 37 | `ltsfurc` | `lts_fur_cutout.shader` | `Hidden/lilToonFurCutout` | `Hidden/*LIL_SHADER_NAME*/FurCutout` |
| 38 | `ltsfurtwo` | `lts_fur_two.shader` | `Hidden/lilToonFurTwoPass` | `Hidden/*LIL_SHADER_NAME*/FurTwoPass` |
| 39 | `ltsfuro` | `lts_furonly.shader` | `_lil/[Optional] lilToonFurOnlyTransparent` | `*LIL_SHADER_NAME*/[Optional] FurOnly/Transparent` |
| 40 | `ltsfuroc` | `lts_furonly_cutout.shader` | `_lil/[Optional] lilToonFurOnlyCutout` | `*LIL_SHADER_NAME*/[Optional] FurOnly/Cutout` |
| 41 | `ltsfurotwo` | `lts_furonly_two.shader` | `_lil/[Optional] lilToonFurOnlyTwoPass` | `*LIL_SHADER_NAME*/[Optional] FurOnly/TwoPass` |
| 42 | `ltsgem` | `lts_gem.shader` | `Hidden/lilToonGem` | `Hidden/*LIL_SHADER_NAME*/Gem` |
| 43 | `ltsfs` | `lts_fakeshadow.shader` | `_lil/[Optional] lilToonFakeShadow` | `*LIL_SHADER_NAME*/[Optional] FakeShadow` |
| 44 | `ltsover` | `lts_overlay.shader` | `_lil/[Optional] lilToonOverlay` | `*LIL_SHADER_NAME*/[Optional] Overlay` |
| 45 | `ltsoover` | `lts_overlay_one.shader` | `_lil/[Optional] lilToonOverlayOnePass` | `*LIL_SHADER_NAME*/[Optional] OverlayOnePass` |
| 46 | `ltslover` | `ltsl_overlay.shader` | `_lil/[Optional] lilToonLiteOverlay` | `*LIL_SHADER_NAME*/[Optional] LiteOverlay` |
| 47 | `ltsloover` | `ltsl_overlay_one.shader` | `_lil/[Optional] lilToonLiteOverlayOnePass` | `*LIL_SHADER_NAME*/[Optional] LiteOverlayOnePass` |
| 48 | `ltsm` | `ltsmulti.shader` | `_lil/lilToonMulti` | `*LIL_SHADER_NAME*/lilToonMulti` |
| 49 | `ltsmo` | `ltsmulti_o.shader` | `Hidden/lilToonMultiOutline` | `Hidden/*LIL_SHADER_NAME*/MultiOutline` |
| 50 | `ltsmref` | `ltsmulti_ref.shader` | `Hidden/lilToonMultiRefraction` | `Hidden/*LIL_SHADER_NAME*/MultiRefraction` |
| 51 | `ltsmfur` | `ltsmulti_fur.shader` | `Hidden/lilToonMultiFur` | `Hidden/*LIL_SHADER_NAME*/MultiFur` |
| 52 | `ltsmgem` | `ltsmulti_gem.shader` | `Hidden/lilToonMultiGem` | `Hidden/*LIL_SHADER_NAME*/MultiGem` |
| 53 | `ltsbaker` | `ltspass_baker.shader` | `Hidden/ltsother_baker` |  |
| 54 | `ltspo` | `ltspass_opaque.shader` | `Hidden/ltspass_opaque` | `Hidden/*LIL_SHADER_NAME*/ltspass_opaque` |
| 55 | `ltspc` | `ltspass_cutout.shader` | `Hidden/ltspass_cutout` | `Hidden/*LIL_SHADER_NAME*/ltspass_cutout` |
| 56 | `ltspt` | `ltspass_transparent.shader` | `Hidden/ltspass_transparent` | `Hidden/*LIL_SHADER_NAME*/ltspass_transparent` |
| 57 | `ltsptesso` | `ltspass_tess_opaque.shader` | `Hidden/ltspass_tess_opaque` | `Hidden/*LIL_SHADER_NAME*/ltspass_tess_opaque` |
| 58 | `ltsptessc` | `ltspass_tess_cutout.shader` | `Hidden/ltspass_tess_cutout` | `Hidden/*LIL_SHADER_NAME*/ltspass_tess_cutout` |
| 59 | `ltsptesst` | `ltspass_tess_transparent.shader` | `Hidden/ltspass_tess_transparent` | `Hidden/*LIL_SHADER_NAME*/ltspass_tess_transparent` |
| 60 |  | `ltspass_bakeramp.shader` | `Hidden/ltsother_bakeramp` |  |
| 61 |  | `ltspass_dummy.shader` | `Hidden/ltspass_dummy` |  |
| 62 |  | `ltspass_lite_cutout.shader` | `Hidden/ltspass_lite_cutout` | `Hidden/*LIL_SHADER_NAME*/ltspass_lite_cutout` |
| 63 |  | `ltspass_lite_opaque.shader` | `Hidden/ltspass_lite_opaque` | `Hidden/*LIL_SHADER_NAME*/ltspass_lite_opaque` |
| 64 |  | `ltspass_lite_transparent.shader` | `Hidden/ltspass_lite_transparent` | `Hidden/*LIL_SHADER_NAME*/ltspass_lite_transparent` |
| 65 |  | `ltspass_proponly.shader` | `Hidden/ltspass_proponly` |  |

## Errors in the Official Custom Shader Templates

### lilSubShaderURP and lilSubShaderHDRP

The `lilSubShaderURP` and `lilSubShaderHDRP` files in the 11 files listed below differ from their counterparts in the main file, so they appear to be incorrect.
The versions in the main file should be correct.

| No. | File name | Original `lilSubShaderURP` | Custom `lilSubShaderURP` | Original `lilSubShaderHDRP` | Custom `lilSubShaderHDRP` |
|-|-|-|-|-|-|
| 1 | `lts_fur_two.lilcontainer` | `DefaultFurTwoPass` | `DefaultFur` | `DefaultFurTwoPass` | `DefaultFur` |
| 2 | `lts_furonly_two.lilcontainer` | `DefaultUsePassFurOnlyTwoPass` | `DefaultUsePassFurOnly` | `DefaultUsePassFurOnlyTwoPass` | `DefaultUsePassFurOnly` |
| 3 | `lts_tess_twotrans.lilcontainer` | `DefaultUsePassTwoSide` | `DefaultUsePass` | `DefaultUsePassTwoSide` | `DefaultUsePass` |
| 4 | `lts_tess_twotrans_o.lilcontainer` | `DefaultUsePassOutlineTwoSide` | `DefaultUsePassOutline` | `DefaultUsePassOutlineTwoSide` | `DefaultUsePassOutline` |
| 5 | `lts_twotrans.lilcontainer` | `DefaultUsePassTwoSide` | `DefaultUsePass` | `DefaultUsePassTwoSide` | `DefaultUsePass` |
| 6 | `lts_twotrans_o.lilcontainer` | `DefaultUsePassOutlineTwoSide` | `DefaultUsePassOutline` | `DefaultUsePassOutlineTwoSide` | `DefaultUsePassOutline` |
| 7 | `ltsl_twotrans.lilcontainer` | `DefaultUsePassTwoSide` | `DefaultUsePass` | `DefaultUsePassTwoSide` | `DefaultUsePass` |
| 8 | `ltsl_twotrans_o.lilcontainer` | `DefaultUsePassOutlineTwoSide` | `DefaultUsePassOutline` | `DefaultUsePassOutlineTwoSide` | `DefaultUsePassOutline` |
| 9 | `ltspass_lite_transparent.lilcontainer` | `DefaultLiteTwoSide` | `DefaultLite` | `DefaultLiteTwoSide` | `DefaultLite` |
| 10 | `ltspass_tess_transparent.lilcontainer` | `DefaultTessellationTwoSide` | `DefaultTessellation` | `DefaultTessellationTwoSide` | `DefaultTessellation` |
| 11 | `ltspass_transparent.lilcontainer` | `DefaultTwoSide` | `Default` | `DefaultTwoSide` | `Default` |

### RenderQueue

As pointed out in [lilxyzw/lilToon#435](https://github.com/lilxyzw/lilToon/pull/435 "lilxyzw/lilToon/pull/435"), the RenderQueue in `ltsmulti_o.lilinternal` is incorrect, as shown below.

| No. | File name | RenderQueue in v2.3.4 | Ideal RenderQueue |
|-|-|-|-|
| 1 | `ltsmulti_o.lilinternal` | `Transparent-100` | ``Geometry`` |

Since `ltsmulti_o.lilcontainer` is the same, it appears that a correction is needed.
