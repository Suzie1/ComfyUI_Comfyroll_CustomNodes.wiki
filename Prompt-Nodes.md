### CR Prompt List
| parameter           | description        | type              | arguments                                      |
| :------------------- | :----------------- | :---------------- | :--------------------------------------------- |
| keyframe_interval   | Keyframe Interval  | INT               | default: 30, min: 0, max: 999, step: 1 |
| loops               | Loops              | INT               | default: 1, min: 1, max: 100            |
| prompt_1            | Prompt 1           | STRING            | multiline: True, default: "prompt"       |
| transition_type1    | Transition Type 1  | COMBO             | `Default`                                      |
| transition_speed1   | Transition Speed 1 | COMBO             | `Default`                                      |
| transition_profile1 | Transition Profile1| COMBO             | `Default`                                      |
| prompt_2            | Prompt 2           | STRING            | multiline: True, default: "prompt"       |
| transition_type2    | Transition Type 2  | COMBO             | `Default`                                      |
| transition_speed2   | Transition Speed 2 | COMBO             | `Default`                                      |
| transition_profile2 | Transition Profile2| COMBO             | `Default`                                      |
| prompt_3            | Prompt 3           | STRING            | multiline: True, default: "prompt"       |
| transition_type3    | Transition Type 3  | COMBO             | `Default`                                      |
| transition_speed3   | Transition Speed 3 | COMBO             | `Default`                                      |
| transition_profile3 | Transition Profile3| COMBO             | `Default`                                      |
| prompt_4            | Prompt 4           | STRING            | multiline: True, default: "prompt"       |
| transition_type4    | Transition Type 4  | COMBO             | `Default`                                      |
| transition_speed4   | Transition Speed 4 | COMBO             | `Default`                                      |
| transition_profile4 | Transition Profile4| COMBO             | `Default`                                      |
| prompt_5            | Prompt 5           | STRING            | multiline: True, default: "prompt"       |
| transition_type5    | Transition Type 5  | COMBO             | `Default`                                      |
| transition_speed5   | Transition Speed 5 | COMBO             | `Default`                                      |
| transition_profile5 | Transition Profile5| COMBO             | `Default`                                      |
| prompt_list    | Prompt List   | PROMPT_LIST  |                |
***
### CR Prompt List Keyframes
| parameter         | description       | type         | arguments        |
| :----------------- | :---------------- | :----------- | :--------------- |
| prompt_list        | Prompt List       | PROMPT_LIST  |                  |
| keyframe_format    | Keyframe Format   | COMBO        | `Deforum`        |
***
### CR Simple Prompt List
| parameter | description | type | arguments |
| :--- | :--- |  :--- |  :--- |
| prompt_1 | Prompt 1 | STRING | multiline: True, default: "prompt" |
| prompt_2 | Prompt 2 | STRING | multiline: True, default: "prompt" |
| prompt_3 | Prompt 3 | STRING | multiline: True, default: "prompt" |
| prompt_4 | Prompt 4 | STRING | multiline: True, default: "prompt" |
| prompt_5 | Prompt 5 | STRING | multiline: True, default: "prompt" |
| simple_prompt_list   | Simple Prompt List   | SIMPLE_PROMPT_LIST |           |
***
### CR Simple Prompt List Keyframes
| parameter            | description               | type                | arguments                                           |
| :------------------- | :------------------------ | :------------------ | :-------------------------------------------------- |
| simple_prompt_list   | Simple Prompt List        | SIMPLE_PROMPT_LIST  |                                                     |
| keyframe_interval    | Keyframe Interval         | INT                 | default: 30, min: 0, max: 999, step: 1    |
| loops                | Loops                     | INT                 | default: 1, min: 1, max: 1000               |
| transition_type      | Transition Type           | COMBO             | `Default`                                      |
| transition_speed     | Transition Speed          | COMBO             | `Default`                                      |
| transition_profile   | Transition Profile        | COMBO             | `Default`                                      |
| keyframe_format      | Keyframe Format           | COMBO               | `Deforum`                                           |
***
### CR Keyframe List
| parameter         | description         | type  | arguments                        |
| :---------------- | :------------------ | :---- | :------------------------------- |
| keyframe_list     | Keyframe List       | STRING| multiline: True, default: "keyframes"  |
| keyframe_format   | Keyframe Format     | COMBO | `Deforum` `CR`                |
***
### CR Encode Scheduled Prompts
| parameter      | description       | type  | arguments                                     |
| :------------- | :---------------- | :---- | :-------------------------------------------- |
| clip           | Clip              | CLIP  |                                              |
| current_prompt | Current Prompt    | STRING| multiline: True                           |
| next_prompt    | Next Prompt       | STRING| multiline: True                           |
| weight         | Weight            | FLOAT | default: 0.0, min: -9999.0, max: 9999.0, step: 0.01 |
***
### CR Load Prompt Style
| parameter  | description | type       | arguments                  |
| :--------- | :---------- | :--------- | :------------------------- |
| style      | Style       | styles     |                           |
| file_type  | File Type   | file_types |                           |

Images:

![prompt schedule](https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes/assets/42118269/b5a91837-d4f7-4467-9336-8d9e700f7a42)

![style prompt schedule](https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes/assets/42118269/7301d489-0821-450a-8378-c783093320bd)

![prompt1](https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes/assets/42118269/a4723a41-7959-4bcd-b39f-6db653b26c98)

![prompt2](https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes/assets/42118269/c3c34262-222a-4a19-b30e-8a17deb08ff0)

![prompt3](https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes/assets/42118269/302d2d00-489e-4480-b4b7-45ebfee1d851)

