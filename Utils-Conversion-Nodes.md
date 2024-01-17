
### CR String To Number
| parameter | description | type | arguments |
| :--- | :--- |  :--- |  :--- |
| text | text input. | STRING | multiline: False, default: "text" |

This node uses the rounding towards positive infinity method when rounding negative numbers.

https://math.stackexchange.com/questions/3448/rules-for-rounding-positive-and-negative-numbers

![CR String to Number](https://github.com/Suzie1/ComfyUI_Comfyroll_CustomNodes/assets/42118269/ecbd5403-9b65-48bb-addf-3f36748c7974)

**Demo Workflow** (right click to save from link)

[CR_String_To_Number_demo1.json](https://github.com/Suzie1/ComfyUI_Comfyroll_CustomNodes/raw/main/workflows/Utils/Conversion/CR_String_To_Number_demo1.json)

***
### CR String To Combo
| parameter | description | type | arguments |
| :--- | :--- |  :--- |  :--- |
| text | input text. | STRING | multiline: False, default: "", forceInput: True |
***
### CR Float To String
| parameter | description | type | arguments |
| :--- | :--- |  :--- |  :--- |
| float | input float. | FLOAT | default: 0.0, min: 0.0, max: 1000000.0 |
***
### CR Float To Integer
| parameter | description | type | arguments |
| :--- | :--- |  :--- |  :--- |
| float | input float. | FLOAT | default: 0.0 |
***
### CR Integer To String
| parameter | description | type | arguments |
| :--- | :--- |  :--- |  :--- |
| int | input integer. | INT | default: 0, min: 0, max: 0xffffffffffffffff |
*** 
### CR Text List To String
| parameter | description | type | arguments |
| :--- | :--- |  :--- |  :--- |
| text_list | input string. | STRING | forceInput: True |
***
### CR Seed to Int

This node was used to convert from the WAS Seed node, but has been superceded by CR Seed.

| parameter | description | type | arguments |
| :--- | :--- |  :--- |  :--- |
| seed | input seed. | SEED |  |

![custom_nodes_image11](https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes/assets/42118269/bd7e3892-f2da-4717-9f1f-c83889686315)

