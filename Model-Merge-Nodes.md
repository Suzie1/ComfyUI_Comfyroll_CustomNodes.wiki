### CR Model Stack

This node provides a convenient way to configure the process of merging multiple models into a new model.

**Input Parameters**
| Parameter         | Description                                        | Type   | Arguments                                                                                        |
| :----------------- | :------------------------------------------------- | :----- | :----------------------------------------------------------------------------------------------- |
| `switch_1`        | Switch for option 1.                                | COMBO   | `Off` `On`                                                                                 |
| `ckpt_name1`      | Checkpoint name for option 1.                       | List of checkpoint files | -                                                                          |
| `model_ratio1`    | Model ratio for option 1.                           | FLOAT  | "default": 1.0, "min": -100.0, "max": 100.0, "step": 0.01                                       |
| `clip_ratio1`     | Clip ratio for option 1.                            | FLOAT  | "default": 1.0, "min": -100.0, "max": 100.0, "step": 0.01                                       |
| `switch_2`        | Switch for option 2.                                | COMBO   | `Off` `On`                                                                                  |
| `ckpt_name2`      | Checkpoint name for option 2.                       | List of checkpoint files | -                                                                          |
| `model_ratio2`    | Model ratio for option 2.                           | FLOAT  | "default": 1.0, "min": -100.0, "max": 100.0, "step": 0.01                                       |
| `clip_ratio2`     | Clip ratio for option 2.                            | FLOAT  | {"default": 1.0, "min": -100.0, "max": 100.0, "step": 0.01                                       |
| `switch_3`        | Switch for option 3.                                | COMBO   | `Off` `On`                                                                                  |
| `ckpt_name3`      | Checkpoint name for option 3.                       | List of checkpoint files | -                                                                          |
| `model_ratio3`    | Model ratio for option 3.                           | FLOAT  | "default": 1.0, "min": -100.0, "max": 100.0, "step": 0.01                                       |
| `clip_ratio3`     | Clip ratio for option 3.                            | FLOAT  | "default": 1.0, "min": -100.0, "max": 100.0, "step": 0.01                                       |

***
### CR Apply Model Merge

**Input Parameters**
| Parameter           | Description                                        | Type             | Arguments                                                                                        |
| :------------------- | :------------------------------------------------- | :--------------- | :----------------------------------------------------------------------------------------------- |
| `model_stack`       | Model stack for specialized stacking.               | MODEL_STACK      | -                                                                                               |
| `merge_method`      | Method for merging models.                          | COMBO             | `Recursive` `Weighted`                                                                                 |
| `normalise_ratios`  | Indicator for normalizing ratios.                   | COMBO | `Yes` `No`                                                                               |
| `weight_factor`     | Weight factor for merging models (Type: FLOAT, Default: 1.0, Min: 0.0, Max: 1.0, Step: 0.01). | FLOAT  | "default": 1.0, "min": 0.0, "max": 1.0, "step": 0.01                                        |


![Model_Merge](https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes/assets/42118269/cfda4861-a04e-4bdb-9115-7bf8b8a0ffb3)
