
![custom_nodes_image5a](https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes/assets/42118269/fb5b009a-c977-46b2-9356-2e0cb58ef73a)

### CR Load LoRA

| Parameter           | Description                                        | Type   | Arguments                                                                                        |
| :------------------- | :------------------------------------------------- | :----- | :----------------------------------------------------------------------------------------------- |
| `model`             | Model for processing.                  | MODEL  | -                                                                                               |
| `clip`              | Clip for processing.                   | CLIP   | -                                                                                               |
| `switch`            | Switch for option.                                 | COMBO   | `On` `Off`                                                                                 |
| `lora_name`         | Lora name for processing.              | List of filenames | folder_paths.get_filename_list("loras")                                                                          |
| `strength_model`    | Strength factor for the model | FLOAT  | "default": 1.0, "min": -10.0, "max": 10.0, "step": 0.01                                      |
| `strength_clip`     | Strength factor for the clip | FLOAT  | "default": 1.0, "min": -10.0, "max": 10.0, "step": 0.01                                       |


***
### CR LoRA Stack
***
### CR Apply LoRA Stack

![Efficiency_Compability](https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes/assets/42118269/3091bd92-74b3-455c-b85e-a0f284d685b3)
