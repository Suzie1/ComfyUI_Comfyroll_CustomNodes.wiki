
### CR Color Tint

Based on Color Tint node by hnmr293. Applies a color tint to the image.

Supports custom colors ✅ Supports batch processing ✅

![CR Color Tint 1](https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes/assets/42118269/26815970-a194-4965-9958-60205fae5f87)

![CR Color Tint](https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes/assets/42118269/0c279396-8595-4303-9c38-1eefb538c4d5)

| Settings | Original Image | Filtered Image |
| --- | --- | --- |
| `yellow` | ![SDXL10__00007_](https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes/assets/42118269/7605f151-5417-47f7-8fe9-382b03e1dd0e) | ![ComfyUI_00062_](https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes/assets/42118269/84375bef-6e9f-4691-9b79-3be515d08dc8) |

***
### CR Halftone Filter

Node coded by Kinglord.
Generates a halftone filter effect.

| Parameter | Options |
| --- | --- |
| `dot_shape` | `elipse`<br/>`rectangle` |
| `resolution` | `normal`<br/>`hi-res (2x output size)` |

Both resolution and antialias_scale affect the output image dimensions.

![CR Halftone Filter](https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes/assets/42118269/2cf9e83a-20a3-4480-9feb-e656fec9f213)

| Settings | Original Image | Filtered Image |
| --- | --- | --- |
| `dot_size = 2, dot_shape = rectangle` | ![ComfyUI_temp_rgztr_00057_](https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes/assets/42118269/3bb8252c-aaf2-40c0-a84d-54fa0e47dbb2) | ![ComfyUI_00030_ (2)](https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes/assets/42118269/0b3e1a5c-ac38-4c40-b606-18c99604958b) |
| `dot_size = 2, dot_shape = rectangle` | ![ComfyUI_temp_tdich_00013_](https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes/assets/42118269/8e8a1032-54fd-4449-aa99-93019dc7edae) | ![ComfyUI_00047_](https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes/assets/42118269/1028208d-6f15-4b2f-81b9-4e3440585b74) |

***
### CR Vignette Filter

Mask output ✅ Supports batch processing ✅

![image](https://github.com/Suzie1/ComfyUI_Comfyroll_CustomNodes/assets/42118269/a15f37af-901e-4432-8987-116b13db470b)

![CR_Vinette_Filter_Demo1_v01](https://github.com/Suzie1/ComfyUI_Comfyroll_CustomNodes/assets/42118269/68f62964-d53e-42be-be9c-42443578118e)

Reversed:

![CR_Vinette_Filter_Demo2_v01](https://github.com/Suzie1/ComfyUI_Comfyroll_CustomNodes/assets/42118269/113eda60-4f1b-4bea-baa6-283006879bee)

**Demo Workflow** (right click to save from link)

[CR_Vignette_Filter_demo1.json](https://github.com/Suzie1/ComfyUI_Comfyroll_CustomNodes/raw/main/workflows/Graphics/Filter/CR_Vignette_Filter_demo1.json)

[CR_Vignette_Filter_demo2.json](https://github.com/Suzie1/ComfyUI_Comfyroll_CustomNodes/raw/main/workflows/Graphics/Filter/CR_Vignette_Filter_demo2.json)
