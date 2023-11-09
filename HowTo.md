# Open a usd file

To open a usd file with usdtweak, you can use usdtweak's file browser under File / Open :


<img width="581" alt="filebrowseropen" src="https://github.com/cpichard/usdtweak/assets/300243/8d9fc7ab-53ad-44b9-8cd2-29fac203f3f2">

It will let you open the file either as a layer or as a stage, with the option of loading the payload when you open the stage. Opening as a layer can be helpful in situation where the renderer or hydra crashes with the stage, it lets you open the usd file without composing the stage, and let you fix the problem.

Alternatively you can drag and drop a usd file from the system file browser to usdtweak, it will be opened as a layer.

# Assign a material to a prim

The easiest way to assign a material to a prim is to use the _Stage property editor_. On selected prim which allow material assigned, you should see a _Material binding_ section with the different bindings per purpose. 

<img width="402" alt="materialsassign1" src="https://github.com/cpichard/usdtweak/assets/300243/b024ec01-2e34-4f54-9590-d7a6d9ea76e5">

Clicking on the cog will show the list of all materials available in the stage and clicking on one of them will assign it to the selected prim for the particular purpose.

<img width="402" alt="materialassign2" src="https://github.com/cpichard/usdtweak/assets/300243/5c57dbba-44cd-4166-a167-f4e3de052189">

