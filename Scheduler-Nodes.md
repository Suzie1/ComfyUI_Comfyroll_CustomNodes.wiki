### CR Prompt Scheduler
| parameter           | description                   | type   | arguments                                          |
| :------------------ | :---------------------------- | :----- | :------------------------------------------------- |
| mode               | Mode                          |        | modes                                              |
| current_frame      | Current Frame                 | INT    | default: 0.0, min: 0.0, max: 9999.0, step: 1.0 |
| default_prompt     | Default Prompt                | STRING | multiline: False, default: "default prompt"  |
| schedule_format    | Schedule Format               | COMBO  | `CR` `Deforum`                                  |
| interpolate_prompt | Interpolate Prompt            | COMBO  | `Yes` `No`                                      |
| schedule       | Schedule            | SCHEDULE |                                              |
| schedule_alias | Schedule Alias      | STRING   | default: prompt: "", multiline: False    |
| keyframe_list  | Keyframe List       | STRING   | multiline: True, default: "keyframe list"|
| prepend_text   | Prepend Text        | STRING   | multiline: True, default: "prepend text" |
| append_text    | Append Text         | STRING   | multiline: True, default: "append text"  |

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
| mode              | Mode               |        | modes                                              |
| current_frame     | Current Frame      | INT    | default: 0.0, min: 0.0, max: 9999.0, step: 1.0 |
| schedule_alias    | Schedule Alias     | STRING | default: "", multiline: False                |
| default_value     | Default Value      | FLOAT  | default: 1.0, min: -9999.0, max: 9999.0, step: 0.01 |
| schedule_format   | Schedule Format    |        | `CR` `Deforum`                                  |
| schedule          | Schedule           | SCHEDULE |                                                |
***
### CR Text Scheduler
| parameter         | description        | type   | arguments                                          |
| :---------------- | :----------------- | :----- | :------------------------------------------------- |
| mode              | Mode               |        | modes                                              |
| current_frame     | Current Frame      | INT    | default: 0.0, min: 0.0, max: 9999.0, step: 1.0} |
| schedule_alias    | Schedule Alias     | STRING | default: "", multiline: False                |
| default_text      | Default Text       | STRING | multiline: False, default: "default text"    |
| schedule_format   | Schedule Format    |        | `CR` `Deforum`                                  |
| schedule          | Schedule           | SCHEDULE |                                               |

***
### CR Load Scheduled Models
| parameter         | description        | type     | arguments                                          |
| :---------------- | :----------------- | :------- | :------------------------------------------------- |
| mode              | Mode               |          | modes                                              |
| current_frame     | Current Frame      | INT      | default: 0.0, min: 0.0, max: 9999.0, step: 1.0} |
| schedule_alias    | Schedule Alias     | STRING   | default: "", multiline: False                |
| default_model     | Default Model      |          | folder_paths.get_filename_list("checkpoints")     |
| schedule_format   | Schedule Format    |          | `CR` `Deforum`                                  |
| model_list        | Model List         | MODEL_LIST|                                                |
| schedule          | Schedule           | SCHEDULE  |                                                |

***
### CR Load Scheduled LoRAs
| parameter         | description        | type      | arguments                                          |
| :---------------- | :----------------- | :-------- | :------------------------------------------------- |
| mode              | Mode               |           | modes                                              |
| model             | Model              | MODEL     |                                                    |
| clip              | Clip               | CLIP      |                                                    |
| current_frame     | Current Frame      | INT       | default: 0.0, min: 0.0, max: 9999.0, step: 1.0 |
| schedule_alias    | Schedule Alias     | STRING    | default: "", multiline: False                |
| default_lora      | Default LoRa       |           | folder_paths.get_filename_list("loras")           |
| strength_model    | Strength Model     | FLOAT     | default: 1.0, min: -10.0, max: 10.0, step: 0.01 |
| strength_clip     | Strength Clip      | FLOAT     | default: 1.0, min: -10.0, max: 10.0, step: 0.01 |
| schedule_format   | Schedule Format    |           | `CR` `Deforum`                                  |
| lora_list         | LoRa List          | LORA_LIST |                                                    |
| schedule          | Schedule           | SCHEDULE  |                                                    |



Images:

![scheduled models loras](https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes/assets/42118269/7aae1406-a53c-4121-ac78-fc8795099246)

![prompt schedule](https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes/assets/42118269/e9878da5-cd23-4a23-8e7c-94b16d267588)

![simple schedulers](https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes/assets/42118269/85da5dc6-7476-48d9-a735-1424cc8694e2)
