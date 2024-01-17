## CR Image Panel
***
## CR Page Layout

![CR Page Layout](https://github.com/Suzie1/ComfyUI_Comfyroll_CustomNodes/assets/42118269/b5e4dba7-49fa-453d-a7f4-05a20645af93)

![ComfyUI_temp_jeydt_00006_](https://github.com/Suzie1/ComfyUI_Comfyroll_CustomNodes/assets/42118269/f54697e9-e831-42fe-a231-9e2187e1f6ad)

***
## CR Image Grid Panel

This node can produce image grids as an output, or as an input to CR Page Layout.

It is also useful for organising multiple preview images in a workflow into a single strip of images.

Here are some example uses:

![CR Image Grid Panel](https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes/assets/42118269/ccc9a1ad-05dd-42f0-97f7-881dbb4470e6)

![CR Image Grid Panel 2](https://github.com/Suzie1/ComfyUI_Comfyroll_CustomNodes/assets/42118269/a5f992cd-c0cd-4a08-8685-b6198483aa80)

![image](https://github.com/Suzie1/ComfyUI_Comfyroll_CustomNodes/assets/42118269/7d204de8-cd3a-482d-a9b6-bc4564c0a441)

![ComfyUI_temp_jvdrk_00167_](https://github.com/Suzie1/ComfyUI_Comfyroll_CustomNodes/assets/42118269/1ab7d31e-9221-446f-8b98-01b7df5b03ef)

**Demo Workflow** (right click to save from link)

[CR_Image_Grid_Panel_demo1.json](https://github.com/Suzie1/ComfyUI_Comfyroll_CustomNodes/raw/main/workflows/Graphics/Layout/CR_Image_Grid_Panel_demo1.json)

[CR_Image_Grid_Panel_demo2.json](https://github.com/Suzie1/ComfyUI_Comfyroll_CustomNodes/raw/main/workflows/Graphics/Layout/CR_Image_Grid_Panel_demo2.json)

***
## CR Image Border

***
## CR Feathered Border

Supports batch processing ✅

![image](https://github.com/Suzie1/ComfyUI_Comfyroll_CustomNodes/assets/42118269/deae31e2-d4c7-443d-9dd0-159388fccb64)

**Demo Workflow** (right click to save from link)

[CR_Feathered_Border_demo1.json](https://github.com/Suzie1/ComfyUI_Comfyroll_CustomNodes/raw/main/workflows/Graphics/Layout/CR_Feathered_Border_demo1.json)

***
## CR Color Panel

***
## CR Simple Text Panel

![CR Simple Text Panel](https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes/assets/42118269/2848623e-701c-4d79-be75-47fbcc0c712e)

**Examples**
| Settings | Output | Settings | Output |
| --- | --- | --- | --- |
| `font_outline_thickness = 50`<br/>`font_outline_color = red` | <img src="https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes/assets/42118269/2cf3e44f-b9e3-4980-ac9c-fd65902238b9" width="192">  | `font_outline_thickness = 5`<br/>`font_outline_color = white` | <img src="https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes/assets/42118269/d74e7d24-a199-4b67-9353-61275d243b48" width="192"> |

***
## CR Overlay Transparent Image

**Image overlayed at 45 degree angle**

![CR Overlay Transparent Image](https://github.com/Suzie1/ComfyUI_Comfyroll_CustomNodes/assets/42118269/5ba2ed56-5e88-45ea-97ca-80fcf03a6de3)

**Image overlayed on a mobile phone template**

![ComfyUI_temp_jvdrk_00005_](https://github.com/Suzie1/ComfyUI_Comfyroll_CustomNodes/assets/42118269/6ccf75e7-d258-4830-9b32-32b8a218099c)

**Spinning overlay image using Auto Queue**

To autorun, tick Extra Options, set batch Count to 1, and tick Auto Queue then press Queue Prompt. To stop, untick Auto Queue.

![Spinning Overlay](https://github.com/Suzie1/ComfyUI_Comfyroll_CustomNodes/assets/42118269/86fcc6e9-bd44-4190-b96c-b5895a63a820)

        Args:
            back_image (torch.Tensor): Background image tensor.
            overlay_image (torch.Tensor): Overlay image tensor.
            transparency (float): Transparency level for the overlay image (0.0 to 1.0).
            offset_x (int): X-coordinate relative to the center of the back image.
            offset_y (int): Y-coordinate relative to the center of the back image.
            rotation_angle (float): Rotation angle in degrees.
            scale_factor (float): Scaling factor for the overlay image.

        Returns:
            torch.Tensor: Resulting image tensor.

**Demo Workflow** (right click to save from link)

[CR_Overlay_Transparent_Image_demo2.json](https://github.com/Suzie1/ComfyUI_Comfyroll_CustomNodes/raw/main/workflows/Graphics/Layout/CR_Overlay_Transparent_Image_demo2.json)

