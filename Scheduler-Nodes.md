### CR Prompt Scheduler

| parameter           | description                   | type   | arguments                                          |
| :------------------ | :---------------------------- | :----- | :------------------------------------------------- |
| mode               | Mode                          | COMBO   | `Default Prompt` `Keyframe List` `Schedule`    |
| current_frame      | Current Frame                 | INT    | default: 0.0, min: 0.0, max: 9999.0, step: 1.0 |
| default_prompt     | Default Prompt                | STRING | multiline: False, default: "default prompt"  |
| schedule_format    | Schedule Format               | COMBO  | `CR` `Deforum`                                  |
| interpolate_prompt | Interpolate Prompt            | COMBO  | `Yes` `No`                                      |
| schedule       | Schedule            | SCHEDULE |                                              |
| schedule_alias | Schedule Alias      | STRING   | default: prompt: "", multiline: False    |
| keyframe_list  | Keyframe List       | STRING   | multiline: True, default: "keyframe list"|
| prepend_text   | Prepend Text        | STRING   | multiline: True, default: "prepend text" |
| append_text    | Append Text         | STRING   | multiline: True, default: "append text"  |

![CR_Prompt_Schedule_demo1](https://github.com/Suzie1/ComfyUI_Comfyroll_CustomNodes/assets/42118269/20577682-3c36-43b9-bc29-f8cb8b8c4c3c)

***
### CR Simple Prompt Scheduler
| parameter         | description           | type   | arguments                                          |
| :---------------- | :-------------------- | :----- | :------------------------------------------------- |
| keyframe_list     | Keyframe List         | STRING | multiline: True, default: "frame_number, text"|
| current_frame     | Current Frame         | INT    | default: 0.0, min: 0.0, max: 9999.0, step: 1.0} |
| keyframe_format   | Keyframe Format       | COMBO  | `CR` `Deforum`                                  |
***
### CR Simple Value Scheduler
| parameter      | description           | type   | arguments                                          |
| :------------- | :-------------------- | :----- | :------------------------------------------------- |
| schedule       | Schedule              | STRING | multiline: True, default: "frame_number, value"} |
| current_frame  | Current Frame         | INT    | default: 0.0, min: 0.0, max: 9999.0, step: 1.0} |
***
### CR Simple Text Scheduler
| parameter      | description           | type   | arguments                                          |
| :------------- | :-------------------- | :----- | :------------------------------------------------- |
| schedule       | Schedule              | STRING | multiline: True, default: "frame_number, text" |
| current_frame  | Current Frame         | INT    | default: 0.0, min: 0.0, max: 9999.0, step: 1.0} |
***
### CR Value Scheduler
| parameter         | description        | type   | arguments                                          |
| :---------------- | :----------------- | :----- | :------------------------------------------------- |
| mode              | Mode               | COMBO  | `Default Value` `Schedule` |
| current_frame     | Current Frame      | INT    | default: 0.0, min: 0.0, max: 9999.0, step: 1.0 |
| schedule_alias    | Schedule Alias     | STRING | default: "", multiline: False                |
| default_value     | Default Value      | FLOAT  | default: 1.0, min: -9999.0, max: 9999.0, step: 0.01 |
| schedule_format   | Schedule Format    | COMBO  | `CR` `Deforum`                                  |
| schedule          | Schedule           | SCHEDULE |                                                |
***
### CR Text Scheduler
| parameter         | description        | type   | arguments                                          |
| :---------------- | :----------------- | :----- | :------------------------------------------------- |
| mode              | Mode               | COMBO  | `Default Text` `Schedule`                         |
| current_frame     | Current Frame      | INT    | default: 0.0, min: 0.0, max: 9999.0, step: 1.0} |
| schedule_alias    | Schedule Alias     | STRING | default: "", multiline: False                |
| default_text      | Default Text       | STRING | multiline: False, default: "default text"    |
| schedule_format   | Schedule Format    | COMBO  | `CR` `Deforum`                                  |
| schedule          | Schedule           | SCHEDULE |                                               |

***
### CR Load Scheduled Models
| parameter         | description        | type     | arguments                                          |
| :---------------- | :----------------- | :------- | :------------------------------------------------- |
| mode              | Mode               | COMBO    | `Load default Model` `Schedule`                   |
| current_frame     | Current Frame      | INT      | default: 0.0, min: 0.0, max: 9999.0, step: 1.0} |
| schedule_alias    | Schedule Alias     | STRING   | default: "", multiline: False                |
| default_model     | Default Model      | COMBO    | List of Models                               |
| schedule_format   | Schedule Format    | COMBO    | `CR` `Deforum`                                  |
| model_list        | Model List         | MODEL_LIST|                                                |
| schedule          | Schedule           | SCHEDULE  |                                                |

***
### CR Load Scheduled LoRAs
| parameter         | description        | type      | arguments                                          |
| :---------------- | :----------------- | :-------- | :------------------------------------------------- |
| mode              | Mode               | COMBO     | `Off` `Load default LoRA` `Schedule`             |
| model             | Model              | MODEL     |                                                    |
| clip              | Clip               | CLIP      |                                                    |
| current_frame     | Current Frame      | INT       | default: 0.0, min: 0.0, max: 9999.0, step: 1.0 |
| schedule_alias    | Schedule Alias     | STRING    | default: "", multiline: False                |
| default_lora      | Default LoRa       | COMBO     | List of LoRAs                                |
| strength_model    | Strength Model     | FLOAT     | default: 1.0, min: -10.0, max: 10.0, step: 0.01 |
| strength_clip     | Strength Clip      | FLOAT     | default: 1.0, min: -10.0, max: 10.0, step: 0.01 |
| schedule_format   | Schedule Format    | COMBO     | `CR` `Deforum`                                  |
| lora_list         | LoRa List          | LORA_LIST |                                                    |
| schedule          | Schedule           | SCHEDULE  |                                                    |



Images:

![scheduled models loras](https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes/assets/42118269/7aae1406-a53c-4121-ac78-fc8795099246)

![prompt schedule](https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes/assets/42118269/e9878da5-cd23-4a23-8e7c-94b16d267588)

![simple schedulers](https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes/assets/42118269/85da5dc6-7476-48d9-a735-1424cc8694e2)
