
![custom_nodes_image5a](https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes/assets/42118269/fb5b009a-c977-46b2-9356-2e0cb58ef73a)

### CR Load LoRA

**Input Parameters**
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

**Input Parameters**
| Parameter          | Description                                        | Type   | Arguments                                                                                        |
| :------------------ | :------------------------------------------------- | :----- | :----------------------------------------------------------------------------------------------- |
| `switch_1`         | Switch for option 1.                                | COMBO   | `Off` `On`                                                                                 |
| `lora_name_1`      | Lora name for option 1.                            | List of Loras     | folder_paths.get_filename_list("loras")                                                                          |
| `model_weight_1`   | Model weight for option 1 | FLOAT  | "default": 1.0, "min": -10.0, "max": 10.0, "step": 0.01                                      |
| `clip_weight_1`    | Clip weight for option 1 | FLOAT  | "default": 1.0, "min": -10.0, "max": 10.0, "step": 0.01                                       |
| `switch_2`         | Switch for option 2.                                | COMBO   | `Off` `On`                                                                                 |
| `lora_name_2`      | Lora name for option 2.                            | List of Loras     | folder_paths.get_filename_list("loras")                                                                          |
| `model_weight_2`   | Model weight for option 2 | FLOAT  | "default": 1.0, "min": -10.0, "max": 10.0, "step": 0.01                                       |
| `clip_weight_2`    | Clip weight for option 2 | FLOAT  | "default": 1.0, "min": -10.0, "max": 10.0, "step": 0.01                                       |
| `switch_3`         | Switch for option 3.                                | COMBO   | `Off` `On`                                                                                 |
| `lora_name_3`      | Lora name for option 3.                            | List of Loras     | folder_paths.get_filename_list("loras")                                                                          |
| `model_weight_3`   | Model weight for option 3 | FLOAT  | "default": 1.0, "min": -10.0, "max": 10.0, "step": 0.01                                       |
| `clip_weight_3`    | Clip weight for option 3 | FLOAT  | "default": 1.0, "min": -10.0, "max": 10.0, "step": 0.01                                       |

***
### CR Apply LoRA Stack

**Input Parameters**
| Parameter       | Description                           | Type         | Arguments             |
| :-------------- | :------------------------------------ | :----------- | :--------------------- |
| `model`         | Model for processing.     | MODEL        | -                     |
| `clip`          | Clip for processing.      | CLIP         | -                     |
| `lora_stack`    | Lora stack.  | LORA_STACK   | -                     |

![Efficiency_Compability](https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes/assets/42118269/3091bd92-74b3-455c-b85e-a0f284d685b3)

