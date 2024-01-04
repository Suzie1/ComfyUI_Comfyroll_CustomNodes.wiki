### CR Simple Schedule
| parameter        | description                                     | type   | arguments                                          |
| :--------------- | :---------------------------------------------- | :----- | :------------------------------------------------- |
| schedule         | Schedule string                                | STRING | multiline: True, default: "frame_number, item_alias, [attr_value1, attr_value2]" |
| schedule_type    | Schedule type                                   | COMBO  | `Value` `Text` `Prompt` `Prompt Weight` `Model` `LoRA` `ControlNet` `Style` `Upscale` `Camera` `Job`                                     |
| schedule_alias   | Schedule alias                                  | STRING | default: "" , multiline: False                 |
| schedule_format  | Schedule format                                | COMBO  | `CR` `Deforum`                                  |
***
### CR Central Schedule
| parameter          | description                                     | type   | arguments                                          |
| :----------------- | :---------------------------------------------- | :----- | :------------------------------------------------- |
| schedule_1         | Schedule string 1                              | STRING | multiline: True, default: "schedule"         |
| schedule_type1     | Schedule type 1                                | COMBO  | `Value` `Text` `Prompt` `Prompt Weight` `Model` `LoRA` `ControlNet` `Style` `Upscale` `Camera` `Job`                                     |
| schedule_alias1    | Schedule alias 1                               | STRING | multiline: False, default: ""                |
| schedule_2         | Schedule string 2                              | STRING | multiline: True, default: "schedule"         |
| schedule_type2     | Schedule type 2                                | COMBO  | `Value` `Text` `Prompt` `Prompt Weight` `Model` `LoRA` `ControlNet` `Style` `Upscale` `Camera` `Job`                                     |
| schedule_alias2    | Schedule alias 2                               | STRING | multiline: False, default: ""                |
| schedule_3         | Schedule string 3                              | STRING | multiline: True, default: "schedule"         |
| schedule_type3     | Schedule type 3                                | COMBO  | `Value` `Text` `Prompt` `Prompt Weight` `Model` `LoRA` `ControlNet` `Style` `Upscale` `Camera` `Job`                                     |
| schedule_alias3    | Schedule alias 3                               | STRING | multiline: False, default: ""                |
| schedule_format    | Schedule format                                | COMBO  | `CR` `Deforum`                                  |
| schedule           | Schedule                                       |        |                                              |
***
### CR Combine Schedules
| parameter      | description     | type     | arguments  |
| :------------- | :-------------- | :------- | :--------- |
| schedule_1     | Schedule 1      | SCHEDULE |            |
| schedule_2     | Schedule 2      | SCHEDULE |            |
| schedule_3     | Schedule 3      | SCHEDULE |            |
| schedule_4     | Schedule 4      | SCHEDULE |            |
***
### CR Output Schedule To File
| parameter          | description                                     | type     | arguments                                          |
| :----------------- | :---------------------------------------------- | :------- | :------------------------------------------------- |
| output_file_path   | Output file path                                | STRING   | multiline: False, default: ""                 |
| file_name          | File name                                       | STRING   | multiline: False, default: ""                 |
| file_extension     | File extension                                  | COMBO    | `txt` `csv`                                    |
| schedule           | Schedule                                        | SCHEDULE |                                                    |
***
### CR Load Schedule From File
| parameter          | description         | type   | arguments                                          |
| :----------------- | :------------------ | :----- | :------------------------------------------------- |
| input_file_path    | Input file path     | STRING | multiline: False, default: ""                 |
| file_name          | File name           | STRING | multiline: False, default: ""                 |
| file_extension     | File extension      | COMBO  | `txt` `csv`                                    |

***
### CR Schedule Input Switch
| parameter  | description          | type    | arguments                                    |
| :--------- | :------------------- | :------ | :------------------------------------------- |
| Input      | Integer Input        | INT     | default: 1, min: 1, max: 2           |
| schedule1  | Schedule 1           | SCHEDULE|                                             |
| schedule2  | Schedule 2           | SCHEDULE|                                             |

***
### CR Bit Schedule

![CR Bit Schedule](https://github.com/Suzie1/ComfyUI_Comfyroll_CustomNodes/assets/42118269/100947d7-1fef-4518-a633-94566eede4a2)

## Images:

![combine](https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes/assets/42118269/210c9340-7194-4119-8a10-eeefb8a3111f)

![simple scheduling](https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes/assets/42118269/cd04a948-4851-4b1c-a4d9-3a1beb1ebdd4)
