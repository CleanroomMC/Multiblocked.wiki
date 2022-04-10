In this page, we will introduce how to create your own multiblock machine. 
It mainly covers how to use mbd's visual editor. How to use CT for more detailed setup see the **CT Section** (TODO).
All controller(multiblock) definitions will be saved in the folder(".minecrafft/config/multiblocked/definition/controller").

Let's try to make an electrolytic machine to electrolyse water(H2O) into hydrogen (H2) and oxygen (O2)
***
### Step 1
First place the machine's general appearance, and use the blueprint right click to select an area.
(Shift-right click to remove the selected area)

![image](https://user-images.githubusercontent.com/18493855/162574677-743e5cb1-45f9-424f-843d-b2a99eacfbe6.png)

### Step 2
Build the blueprint table in the world and put the blueprint into the container of the table. Btw, the blueprint table will run through all aspects of MBD. For how to build it, you can refer to the **JEI page** (U key) or use **Builder** to right-click on the controller for automatic building (more details here TODO).

![image](https://user-images.githubusercontent.com/18493855/162575210-75cfda22-db37-432f-b46a-e50b3a43faeb.png)

### Step 3
Right-click the controller to open the GUI -> controller block -> select the blueprint -> select a position and a facing as the controller block and its front facing (cant be the `up` or `down`) -> click the button to open the visual editor.

![image](https://user-images.githubusercontent.com/18493855/162575479-62ea9e32-f2d8-421e-b287-da5d013a892f.png)

### Step 4
This is where you can set up all the details of the controller block, rendering, logic, recipe, and so on. Details are as follows:

S1: basic setup

![image](https://user-images.githubusercontent.com/18493855/162576146-0d940a66-6f00-4253-a620-fcdbe17bb8b5.png)

1. `Registry Name`: controller's registry name is unique, be sure to set it first each time you create a new controller.
2. `allowRotate`: whether the controller is allowed rotation, and the relative position of the multiblock determined by the controller's front facing. If disabled, the controller always faces north, and there is no orientation restriction for formed checking.
3. `showInJei`: whether to display this block in JEI.
4. `isOpaqueCube`: this is an **important** property!!!! If your model (renderer) is not **Opaque block** please do not check it, otherwise causing potential render problems. Check it for better performance (face culling, etc., although not as necessary) when you sure your model is complete full blocks.
5. `needCatalyst`: If `false`, **automatic** formed checking. If `true`, player need to provide a **catalyst** and right-click the controller to trigger formed checking. You can set the catalyst by dragging items from JEI into `Catalyst`. (Please note that jeI is not in cheating mode)
6. `consumeCatalyst`: If the catalyst is needed, whether to consume the catalyst (consume one).
7. `baseRenderer`: unformed status renderer. Configure the renderer by clicking the Settings button (refer to [`renderer`](https://github.com/CleanroomMC/Multiblocked/wiki/Tutorial:-Renderer) for more details).
8. `formedRenderer`: formed status renderer.
9. `workingRenderer`: working status renderer.

`baseRenderer`is a required, the other two are optional. The priority of renderers: `workingRenderer` > `formedRenderer` > `baseRenderer`. 

---------------------

S2: structure pattern setup

![image](https://user-images.githubusercontent.com/18493855/162577826-b2068293-a27b-4c9c-94c0-68fdab863720.png)

You can check the structure formed in (1). Details of the pattern can be set here, such as candidate blocks for each position, whether to use gregtech's slice extension structure, whether to disabled rendering of certain position after the structure is formed, and so on. This setting in (2) is somewhat complex, please refer to [Pattern](https://github.com/CleanroomMC/Multiblocked/wiki/Tutorial:-Pattern). We don't do too much setup here, we just disable the rendering of the `Andesite` Block after the structure is formed. The Settings are as follows:

![image](https://user-images.githubusercontent.com/18493855/162578168-c208a190-5c06-4fc6-9e87-f1248cf3adb5.png)
![image](https://user-images.githubusercontent.com/18493855/162578192-b7914adf-a334-4f12-a842-a55178c8fbc2.png)

Don't forget to save pattern after setting. Press Esc to discard the changes and return to the previous page.

---------------------

S3: recipe map setup

![image](https://user-images.githubusercontent.com/18493855/162578333-cea75122-f8e6-45d2-8c60-c6bbb590e5ab.png)

As shown in (1), an `empty` `RecipeMap` (built-in `RecipeMap`) is used by default. Press the button (2) to create a new `RecipeMap`. See [RecipeMap](https://github.com/CleanroomMC/Multiblocked/wiki/Tutorial:-RecipeMap) for more details about `RecipeMap` editor. Our setup is as follows:

![image](https://user-images.githubusercontent.com/18493855/162579545-8d3f26e6-5b10-4bc0-b882-bc45fbdef612.png)

---------------------

F: finish

![image](https://user-images.githubusercontent.com/18493855/162578818-124d3001-1673-4ac2-bb5b-18c3b3b1e5c5.png)

You can view/copy the configuration of the multiblock here. Finally, don't forget to save the controller in (1) and press Esc to discard the changes.


***

### Step 5
Don't forget to save everything. Now, lets restart the game and see what it goes.

![tutorial1](https://user-images.githubusercontent.com/18493855/162580454-101ee9ac-375d-4dd8-ae1c-52872395f21f.gif)

