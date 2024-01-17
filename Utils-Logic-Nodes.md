
![custom_nodes_image9](https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes/assets/42118269/cbb1e7d8-5cce-4e82-895a-5378c08d8a09)

The node display name and labels on inputs can be edited via the GUI, if you want to customise the switch nodes.
***
### CR Image Input Switch

Both IMAGE inputs are optional.

The node must have at least one valid input.

| parameter | description | type | arguments |
| :--- | :--- |  :--- |  :--- |
| Input | Picking which image to go with. | INT | default: 1, min: 1, max: 2 |
| image1 | The first image. | IMAGE |  |
| image2 | The second image. | IMAGE |  |

![CR Image Input Switch 2](https://github.com/Suzie1/ComfyUI_Comfyroll_CustomNodes/assets/42118269/9f6495a5-25ea-43f1-812b-4d8568b37f31)

***
### CR Image Input Switch (4 way)

This node works in the same way as the node above, but with four image input options.

| parameter | description | type | arguments |
| :--- | :--- |  :--- |  :--- |
| Input | Picking which image to go with. | INT | default: 1, min: 1, max: 4 |
| image1 | The first image. | IMAGE |  |
| image2 | The second image. | IMAGE |  |
| image3 | The third image. | IMAGE |  |
| image4 | The fourth image. | IMAGE |  |

***
### CR Latent Input Switch

The node must have at least one valid input.

| parameter | description | type | arguments |
| :--- | :--- |  :--- |  :--- |
| Input | Picking which latent to go with. | INT | default: 1, min: 1, max: 2 |
| latent1 | The first latent. | LATENT |  |
| latent2 | The second latent. | LATENT |  |

![CR Latent Input Switch](https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes/assets/42118269/eb3dd2d6-366c-4220-b8bf-a6c5e7142fa7)

***
### CR Conditioning Input Switch

The node must have at least one valid input.

| parameter | description | type | arguments |
| :--- | :--- |  :--- |  :--- |
| Input | Picking which conditioning to go with. | INT | default: 1, min: 1, max: 2 |
| conditioning1 | The first conditioning. | CONDITIONING |  |
| conditioning2 | The second conditioning. | CONDITIONING |  |
***
### CR Clip Input Switch

The node must have at least one valid input.

| parameter | description | type | arguments |
| :--- | :--- |  :--- |  :--- |
| Input | Picking which clip to go with. | INT | default: 1, min: 1, max: 2 |
| clip1 | The first clip. | CLIP |  |
| clip2 | The second clip. | CLIP |  |
***
### CR Model Input Switch

The node must have at least one valid input.

| parameter | description | type | arguments |
| :--- | :--- |  :--- |  :--- |
| Input | Picking which model to go with. | INT | default: 1, min: 1, max: 2 |
| model1 | The first model. | MODEL |  |
| model2 | The second model. | MODEL |  |
***
### CR ControlNet Input Switch

The node must have at least one valid input.

| parameter | description | type | arguments |
| :--- | :--- |  :--- |  :--- |
| Input | Picking which ControlNet to go with. | INT | default: 1, min: 1, max: 2 |
| control_net1 | The first ControlNet. | CONTROL_NET |  |
| control_net2 | The second ControlNet. | CONTROL_NET |  |
***
### CR VAE Input Switch

The node must have at least one valid input.

| parameter | description | type | arguments |
| :--- | :--- |  :--- |  :--- |
| Input | Picking which VAE to go with. | INT | default: 1, min: 1, max: 2 |
| VAE1 | The first VAE. | VAE |  |
| VAE2 | The second VAE. | VAE |  |
***
### CR Text Input Switch

The node must have at least one valid input.

| parameter | description | type | arguments |
| :--- | :--- |  :--- |  :--- |
| Input | Picking which text to go with. | INT | default: 1, min: 1, max: 2 |
| text1 | The first text. | STRING |  |
| text2 | The second text. | STRING |  |

![image](https://github.com/Suzie1/ComfyUI_Comfyroll_CustomNodes/assets/42118269/81bdc78a-03d1-4af8-b31b-cea888dfff75)

**Demo Workflow** (right click to save from link)

[CR_Text_Input_Switch_demo1.json](https://github.com/Suzie1/ComfyUI_Comfyroll_CustomNodes/raw/main/workflows/Utils/Logic/CR_Text_Input_Switch_demo1.json)

***
### CR Text Input Switch (4 way)

This node works in the same way as the node above, but with four image input options.

| parameter | description | type | arguments |
| :--- | :--- |  :--- |  :--- |
| Input | Picking which text to go with. | INT | default: 1, min: 1, max: 4 |
| text1 | The first text. | STRING |  |
| text2 | The second text. | STRING |  |
| text3 | The third text. | STRING |  |
| text4 | The fourth text. | STRING |  |
***
### CR Switch Model and CLIP
| parameter | description | type | arguments |
| :--- | :--- |  :--- |  :--- |
| Input | Picking which model and clip to go with | INT | default: 1, min: 1, max: 2 |
| model1 | The first model. | MODEL | |
| clip1 | The first clip. | CLIP | |
| model2 | The second model. | MODEL | |
| clip2 | The second clip. | CLIP | |