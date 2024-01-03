
![index nodes](https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes/assets/42118269/90f5e570-23a4-4cc2-bbe0-0e7c2b3a6f55)

### CR Index
| parameter | description | type | arguments |
| :--- | :--- |  :--- |  :--- |
| index | the index identifier. | INT | default: 1, min: 0, max: 10000 |
| print_to_console | printing to the console | COMBO | `Yes` `No` |
***
### CR Index Increment
| parameter | description | type | arguments |
| :--- | :--- |  :--- |  :--- |
| index | the index integer. | INT | default: 1, min: -10000, max: 10000 |
| interval | interval moving the index. | INT | default: 1, min: -10000, max: 10000 |
***
### CR Index Multiply
| parameter | description | type | arguments |
| :--- | :--- |  :--- |  :--- |
| index | The starting index. | INT | default: 1, min: 0, max: 10000 |
| factor | Multiplying the index by the factor. | INT | default: 1, min: 0, max: 10000 |
***
### CR Index Reset
| parameter | description | type | arguments |
| :--- | :--- |  :--- |  :--- |
| index | The starting index. | INT | default: 1, min: 0, max: 10000 |
| reset_to | Setting the reset index. | INT | default: 1, min: 0, max: 10000 |
***
### CR Trigger
| parameter | description | type | arguments |
| :--- | :--- |  :--- |  :--- |
| index | The starting index. | INT | default: 0.0, min: 0.0, max: 9999.0, step: 1.0 |
| trigger_value | The number something will trigger on. | INT | default: 1, min: 0, max: 10000 |


