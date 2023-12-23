
![custom_nodes_image8a](https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes/assets/42118269/69a2c960-3a18-4fe1-bfad-2594b1b4379b)

### CR Apply ControlNet
***
### CR Multi-ControlNet Stack
***
### CR Apply Multi-ControlNet Stack

The method used in CR Apply Multi-ControlNet is to chain the conditioning so that the output from the first Controlnet becomes the input to the second.

![Efficiency_Compability](https://github.com/RockOfFire/ComfyUI_Comfyroll_CustomNodes/assets/42118269/c585bd3f-317b-4cec-b821-6da377348b5a)

![image](https://github.com/Suzie1/ComfyUI_Comfyroll_CustomNodes/assets/42118269/2387112a-9558-4858-a426-e38dfdf810cb)

**Multi-ControlNet compatability with Efficiency nodes**

CR LoRA Stack and CR Multi-ControlNet Stack are both compatible with the Efficient Loader node, in Efficiency nodes by LucianoCirino.

CR Apply Multi-ControlNet Stack can accept inputs from the Control Net Stacker node in the Efficiency nodes (see diagram in Node Images below).
