In this page, we will show you how to create a custom renderer (model). Mbd comes with 7 built-in renderers: 
`Java Model`, `BlockState Model`, `B3D Model`, `OBJ Model`, `GregTech Model`, `Textured Particle`, and `GeckoLib Model`.
MBD also provides APIs that allows other mods to register new renderers, see TODO. In addition, MBD provides support **emissive texture**, **multi-layer model** for all renderers, see TODO for details.

![image](https://user-images.githubusercontent.com/18493855/162584959-3c30dc65-c52b-4723-afb4-dadc728c0c5f.png)

Mbd proposes a visual editor for renderer settings. Blueprint Table GUI -> renderer assistant -> IRenderer Helper.
1. Select a renderer.
2. After completing the renderer Settings, click "Update" to view the updated render results.
3. Resources refresh will cause the game to stall for a while. Must refresh to display models which have never been loaded before (obj, b3d, and geo). Also need to refresh if the texture is not loaded.

Mbd also provided a feature as the `ResourceLoader` mod, allows users to add local file resources. (under the ".minecrafft/config/multiblocked" by default)

***

### Java Model
`Java Model`denote to the **JSON** model for the Java version of Minecraft. 
If you don't know how to make a JSON model, check out Minecraft Wiki and Blockbench.

_**It should be noted that North is the front of the model**_


Please save your model in the `models` folder(".minecrafft/config/multiblocked/assets/multiblocked/models"). Of course, without restarting the game, mbd allows to dynamically add and select any models in game. Select the model via the file selector, and when you have selected the model, don't forget to update it. 

![image](https://user-images.githubusercontent.com/18493855/162585466-c284b061-0fde-42cb-af0d-4de0ca65350e.png)

Clicking the `F` button to open a file selector:
1. select a model file.
2. open the corresponding folder.

**Note** if your model's texture is missing, probably because it was not loaded before, you can try to load textures by clicking the `refresh` button.

![image](https://user-images.githubusercontent.com/18493855/162585340-573e9123-aeea-424e-9cae-d5227be3169c.png)

