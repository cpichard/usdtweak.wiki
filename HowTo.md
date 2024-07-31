# Open a usd file

To open a usd file with usdtweak, you can use usdtweak's file browser under File / Open :


<img width="580" alt="filebrowseropen" src="https://github.com/cpichard/usdtweak/assets/300243/8d9fc7ab-53ad-44b9-8cd2-29fac203f3f2">

It will let you open the file either as a layer or as a stage, with the option of loading the payload when you open the stage. Opening as a layer can be helpful in situation where the renderer or hydra crashes with the stage, it lets you open the usd file without composing the stage, and let you fix the problem. Using 'Open as stage' will load only scene layer properties and metadata, no geometry will be loaded, this is also useful for opening inspecting a large scene without the overhead of loading all geometry.

To load the stage after opening right click the file in the content browser and select 'Load as stage'

<img width="600" alt="load stage after opening" src="https://github.com/user-attachments/assets/75ca4aee-cd65-4afd-a0ef-e5be36bcaafa">

Alternatively you can drag and drop a usd file from the system file browser to usdtweak, it will be opened as a layer.

# Payloads

<img width="600" alt="payload option" src="https://github.com/user-attachments/assets/30a7ecfc-d941-4f18-966e-d235bbf3c205">

Unchecking 'Load payload' defers the loading of any payload in the scene, this is useful for inspecting large scenes when loading all geometry isn't required.


# Assign a material to a prim

The easiest way to assign a material to a prim is to use the _Stage property editor_. On selected prim which allow material assigned, you should see a _Material binding_ section with the different bindings per purpose. 

<img width="402" alt="materialsassign1" src="https://github.com/cpichard/usdtweak/assets/300243/b024ec01-2e34-4f54-9590-d7a6d9ea76e5">

Clicking on the cog will show the list of all materials available in the stage and clicking on one of them will assign it to the selected prim for the particular purpose.

<img width="402" alt="materialassign2" src="https://github.com/cpichard/usdtweak/assets/300243/5c57dbba-44cd-4166-a167-f4e3de052189">

