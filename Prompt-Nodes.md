Deprecated Nodes:
* CR Prompt List
* CR Prompt List Keyframes
* CR Simple Prompt List
* CR Simple Prompt List Keyframes
                                       |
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

![prompt3](https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes/assets/42118269/302d2d00-489e-4480-b4b7-45ebfee1d851)

