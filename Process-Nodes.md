### CR Batch Process Switch
| parameter | description | type | arguments |
| :--- | :--- |  :--- |  :--- |
| Input | Picking between "image" or "image batch". | COMBO | `image` `image batch` |
| image | The input representing a single image. | IMAGE | |
| image_batch | The input representing a batch of images. | IMAGE | |
***
### CR Img2Img Process Switch
| parameter | description | type | arguments |
| :--- | :--- |  :--- |  :--- |
| Input | Picking between "txt2img" or "img2img". | COMBO | `txt2img` `img2img` |
| txt2img | The input representing text-to-image. | LATENT | |
| img2img | The input representing image-to-image. | LATENT | |
***
### CR Hires Fix Process Switch
| parameter | description | type | arguments |
| :--- | :--- |  :--- |  :--- |
| Input | Picking between "latent_upscale" or "image_upscale". | COMBO | ["latent_upscale", "image_upscale"] |
| latent_upscale | Input representing a latent upscale. | LATENT | |
| image_upscale | Input representing an image upscale. | LATENT | |
