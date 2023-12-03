### CR Upscale Image

**Input Parameters**
| Parameter          | Description                                             | Type   | Arguments                                                                                         |
| :------------------ | :------------------------------------------------------ | :----- | :------------------------------------------------------------------------------------------------- |
| `image`            | Input image to be upscaled.                             | IMAGE  | -                                                                                                |
| `upscale_model`    | Upscale model path.                                     | List of model names   | `folder_paths.get_filename_list("upscale_models")`                                               |
| `mode`             | Mode of operation, either "rescale" or "resize".        | COMBO   | `rescale` `resize`                                                                        |
| `rescale_factor`   | Factor by which the image should be rescaled.           | FLOAT  | "default": 2, "min": 0.01, "max": 16.0, "step": 0.01                                           |
| `resize_width`     | Width to resize the image.                               | INT    | "default": 1024, "min": 1, "max": 48000, "step": 1                                              |
| `resampling_method`| Resampling method for image processing.                 | COMBO   | `lanczos` `nearest` `bilinear` `bicubic`                                                                         |
| `supersample`      | Boolean indicating whether to supersample the image.    | COMBO   | `true` `false`                                                                           |
| `rounding_modulus` | Modulus used for rounding during the upscale process.    | INT    | "default": 8, "min": 8, "max": 1024, "step": 8                                                |

![upscale1](https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes/assets/42118269/8bb68903-2071-4a38-9314-f5d1cf33946f)

***
### CR Multi Upscale Stack

**Input Parameters**
| Parameter           | Description                                             | Type   | Arguments                                                                                         |
| :------------------- | :------------------------------------------------------ | :----- | :------------------------------------------------------------------------------------------------- |
| `switch_1`          | Switch for option 1.                                    | COMBO   | `On` `Off`                                                                                 |
| `upscale_model_1`   | Upscale model for option 1.                             | List of model names   | `folder_paths.get_filename_list("upscale_models")`                                                                                     |
| `rescale_factor_1`  | Rescale factor for option 1.                            | FLOAT  | "default": 2, "min": 0.01, "max": 16.0, "step": 0.01                                          |
| `switch_2`          | Switch for option 2.                                    | COMBO   | `On` `Off`                                                                                  |
| `upscale_model_2`   | Upscale model for option 2.                             | List of model names   | `folder_paths.get_filename_list("upscale_models")`                                                                                     |
| `rescale_factor_2`  | Rescale factor for option 2.                            | FLOAT  | "default": 2, "min": 0.01, "max": 16.0, "step": 0.01                                          |
| `switch_3`          | Switch for option 3.                                    | COMBO   | `On` `Off`                                                                                  |
| `upscale_model_3`   | Upscale model for option 3.                             | List of model names   |  `folder_paths.get_filename_list("upscale_models")`                                                                                    |
| `rescale_factor_3`  | Rescale factor for option 3.                            | FLOAT  | "default": 2, "min": 0.01, "max": 16.0, "step": 0.01                                         |

***
### CR Apply Multi Upscale

**Input Parameters**
| Parameter           | Description                                        | Type              | Arguments                                                                                        |
| :------------------- | :------------------------------------------------- | :---------------- | :----------------------------------------------------------------------------------------------- |
| `image`             | Input image to be upscaled.                        | IMAGE             | -                                                                                               |
| `resampling_method` | Resampling method for image processing.            | List              | `lanczos` `nearest` `bilinear` `bicubic`                                                                            |
| `supersample`       | Boolean indicating whether to supersample the image. | List of ["true", "false"] | `true` `false`                                                                         |
| `rounding_modulus`  | Modulus used for rounding during the upscale process. | INT             | "default": 8, "min": 8, "max": 1024, "step": 8                                                |
| `upscale_stack`     | Upscale stack for specialized upscaling.           | UPSCALE_STACK     | -                                                                                               |

![upscale2](https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes/assets/42118269/a1236def-060e-4d0c-bfe8-e4f5c667838f)


