### CR Model List
| parameter   | description        | type              | arguments                                        |
| :---------- | :----------------- | :---------------- | :----------------------------------------------- |
| ckpt_name1  | Checkpoint Name 1  | COMBO             | `None` List of Models                             |
| alias1      | Alias 1            | STRING            | multiline: False, default: ""                     |
| ckpt_name2  | Checkpoint Name 2  | COMBO             | `None` List of Models                             |
| alias2      | Alias 2            | STRING            | multiline: False, default: ""               |
| ckpt_name3  | Checkpoint Name 3  | COMBO             | `None` List of Models                             |
| alias3      | Alias 3            | STRING            | multiline: False, default: ""               |
| ckpt_name4  | Checkpoint Name 4  | COMBO             | `None` List of Models                             |
| alias4      | Alias 4            | STRING            | multiline: False, default: ""               |
| ckpt_name5  | Checkpoint Name 5  | COMBO             | `None` List of Models                             |
| alias5      | Alias 5            | STRING            | multiline: False, default: ""               |
| model_list  | Model List         | MODEL_LIST        |           |
***
### CR LoRA List
| parameter         | description         | type          | arguments                                            |
| :---------------- | :------------------ | :------------ | :--------------------------------------------------- |
| lora_name1        | LoRa Name 1         | COMBO         | `None` List of LoRAs                                  |
| alias1            | Alias 1             | STRING        | multiline: False, default: ""                   |
| model_strength_1  | Model Strength 1    | FLOAT         | default: 1.0, min: -10.0, max: 10.0, step: 0.01 |
| clip_strength_1   | Clip Strength 1     | FLOAT         | default: 1.0, min: -10.0, max: 10.0, step: 0.01 |
| lora_name2        | LoRa Name 2         | COMBO         | `None` List of LoRAs                                  |
| alias2            | Alias 2             | STRING        | multiline: False, default: ""                   |
| model_strength_2  | Model Strength 2    | FLOAT         | default: 1.0, min: -10.0, max: 10.0, step: 0.01 |
| clip_strength_2   | Clip Strength 2     | FLOAT         | default: 1.0, min: -10.0, max: 10.0, step: 0.01 |
| lora_name3        | LoRa Name 3         | COMBO         | `None` List of LoRAs                                  |
| alias3            | Alias 3             | STRING        | multiline: False, default: ""                   |
| model_strength_3  | Model Strength 3    | FLOAT         | default: 1.0, min: -10.0, max: 10.0, step: 0.01 |
| clip_strength_3   | Clip Strength 3     | FLOAT         | default: 1.0, min: -10.0, max: 10.0, step: 0.01 |
| lora_list         | LoRa List           | lora_LIST     |           |
***
### CR Text List
| parameter | description | type   | arguments                              |
| :-------- | :---------- | :----- | :------------------------------------- |
| text_1    | Text 1      | STRING | multiline: False, default: ""    |
| alias1    | Alias 1     | STRING | multiline: False, default: ""    |
| text_2    | Text 2      | STRING | multiline: False, default: ""    |
| alias2    | Alias 2     | STRING | multiline: False, default: ""    |
| text_3    | Text 3      | STRING | multiline: False, default: ""    |
| alias3    | Alias 3     | STRING | multiline: False, default: ""    |
| text_4    | Text 4      | STRING | multiline: False, default: ""    |
| alias4    | Alias 4     | STRING | multiline: False, default: ""    |
| text_5    | Text 5      | STRING | multiline: False, default: ""    |
| alias5    | Alias 5     | STRING | multiline: False, default: ""    |
| text_list | Text List   | text_LIST |           |
***
### CR Text List Simple
| parameter         | description      | type               | arguments                                      |
| :---------------- | :--------------- | :----------------- | :--------------------------------------------- |
| text_1            | Text 1           | STRING             | multiline: False, default: ""             |
| text_2            | Text 2           | STRING             | multiline: False, default: ""             |
| text_3            | Text 3           | STRING             | multiline: False, default: ""             |
| text_4            | Text 4           | STRING             | multiline: False, default: ""             |
| text_5            | Text 5           | STRING             | multiline: False, default: ""             |
| text_list_simple  | Text List Simple | TEXT_LIST_SIMPLE   |                                                |
***
### CR Image List
| parameter  | description  | type       | arguments                                   |
| :--------- | :----------- | :--------- | :------------------------------------------ |
| image_1    | Image 1      | IMAGE      |                                             |
| alias1     | Alias 1      | STRING     | multiline: False, default: ""          |
| image_2    | Image 2      | IMAGE      |                                             |
| alias2     | Alias 2      | STRING     | multiline: False, default: ""          |
| image_3    | Image 3      | IMAGE      |                                             |
| alias3     | Alias 3      | STRING     | multiline: False, default: ""          |
| image_4    | Image 4      | IMAGE      |                                             |
| alias4     | Alias 4      | STRING     | multiline: False, default: ""          |
| image_5    | Image 5      | IMAGE      |                                             |
| alias5     | Alias 5      | STRING     | multiline: False, default: ""          |
| image_list | Image List   | image_LIST |                                             |
***
### CR Image List Simple
| parameter           | description        | type              | arguments                                      |
| :------------------- | :----------------- | :---------------- | :--------------------------------------------- |
| image_1             | Image 1            | IMAGE             |                                                |
| image_2             | Image 2            | IMAGE             |                                                |
| image_3             | Image 3            | IMAGE             |                                                |
| image_4             | Image 4            | IMAGE             |                                                |
| image_5             | Image 5            | IMAGE             |                                                |
| image_list_simple   | Image List Simple  | IMAGE_LIST_SIMPLE |                                                |