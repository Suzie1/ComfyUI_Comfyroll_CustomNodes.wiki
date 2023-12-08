### CR Cycle Models
| parameter        | description        | type      | arguments                                          |
| :--------------- | :----------------- | :-------- | :------------------------------------------------- |
| mode             | Mode               | COMBO     | `Off` `Sequential`                                 |
| model            | Model              | MODEL     |                                                    |
| clip             | Clip               | CLIP      |                                                    |
| model_list       | Model List         | MODEL_LIST|                                                    |
| frame_interval   | Frame Interval     | INT       | default: 30, min: 0, max: 999, step: 1   |
| loops            | Loops              | INT       | default: 1, min: 1, max: 1000               |
| current_frame    | Current Frame      | INT       | default: 0.0, min: 0.0, max: 9999.0, step: 1.0 |
***
### CR Cycle LoRAs
| parameter        | description        | type      | arguments                                          |
| :--------------- | :----------------- | :-------- | :------------------------------------------------- |
| mode             | Mode               | COMBO     | `Off` `Sequential`                              |
| model            | Model              | MODEL     |                                                    |
| clip             | Clip               | CLIP      |                                                    |
| lora_list        | LoRa List          | LORA_LIST |                                                    |
| frame_interval   | Frame Interval     | INT       | default: 30, min: 0, max: 999, step: 1   |
| loops            | Loops              | INT       | default: 1, min: 1, max: 1000               |
| current_frame    | Current Frame      | INT       | default: 0.0, min: 0.0, max: 9999.0, step: 1.0 |
***
### CR Cycle Text
| parameter        | description        | type      | arguments                                          |
| :--------------- | :----------------- | :-------- | :------------------------------------------------- |
| mode             | Mode               | COMBO     | `Sequential`                                        |
| text_list        | Text List          | TEXT_LIST |                                                    |
| frame_interval   | Frame Interval     | INT       | default: 30, min: 0, max: 999, step: 1   |
| loops            | Loops              | INT       | default: 1, min: 1, max: 1000               |
| current_frame    | Current Frame      | INT       | default: 0.0, min: 0.0, max: 9999.0, step: 1.0 |
***
### CR Cycle Text Simple
| parameter        | description        | type   | arguments                                          |
| :--------------- | :----------------- | :----- | :------------------------------------------------- |
| mode             | Mode               | COMBO  | `Sequential`                                       |
| frame_interval   | Frame Interval     | INT    | default: 30, min: 0, max: 999, step: 1   |
| loops            | Loops              | INT    | default: 1, min: 1, max: 1000               |
| current_frame    | Current Frame      | INT    | default: 0.0, min: 0.0, max: 9999.0, step: 1.0 |
| text_1            | Text 1               | STRING | multiline: False, default: ""               |
| text_2            | Text 2               | STRING | {multiline: False, default: ""               |
| text_3            | Text 3               | STRING | multiline: False, default: ""               |
| text_4            | Text 4               | STRING | multiline: False, default: ""               |
| text_5            | Text 5               | STRING | multiline: False, default: ""               |
| text_list_simple  | Text List Simple     | TEXT_LIST_SIMPLE |                                    |
***
### CR Cycle Images
| parameter        | description        | type      | arguments                                          |
| :--------------- | :----------------- | :-------- | :------------------------------------------------- |
| mode             | Mode               |  COMBO    | `Sequential`                                        |
| image_list       | Image List         | IMAGE_LIST|                                                    |
| frame_interval   | Frame Interval     | INT       | default: 30, min: 0, max: 999, step: 1   |
| loops            | Loops              | INT       | default: 1, min: 1, max: 1000               |
| current_frame    | Current Frame      | INT       | default: 0.0, min: 0.0, max: 9999.0, step: 1.0 |
***
### CR Cycle Images Simple
| parameter        | description        | type   | arguments                                          |
| :--------------- | :----------------- | :----- | :------------------------------------------------- |
| mode             | Mode               | COMBO  | `Sequential`                                       |
| frame_interval   | Frame Interval     | INT    | default: 30, min: 0, max: 999, step: 1   |
| loops            | Loops              | INT    | default: 1, min: 1, max: 1000               |
| current_frame    | Current Frame      | INT    | default: 0.0, min: 0.0, max: 9999.0, step: 1.0 |
| image_1            | Image 1            | IMAGE              |                         |
| image_2            | Image 2            | IMAGE              |                         |
| image_3            | Image 3            | IMAGE              |                         |
| image_4            | Image 4            | IMAGE              |                         |
| image_5            | Image 5            | IMAGE              |                         |
| image_list_simple  | Image List Simple  | IMAGE_LIST_SIMPLE  |                         |

Images:

![Cyclers](https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes/assets/42118269/3eda874e-3013-4016-96cf-4ac047c829d0)]

![Cyclers_05](https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes/assets/42118269/2d80edf0-7374-4765-9333-e7c3391232b1)

![text cyclers](https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes/assets/42118269/5c99d88e-fc3e-4bb1-bccd-aeed5e245259)

![image cycler nodes](https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes/assets/42118269/d2c553ab-ea83-44dd-add7-2e6fd8d3de0c)
