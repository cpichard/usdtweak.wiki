To create a new scene and compose existing usd files together can be achived by first creating a new scene from the UI:

![image](https://github.com/user-attachments/assets/77c45bfc-b520-442f-8206-187f2871ce93)

Enter scene name and save in the desired location.

To start composing other usd files together, first add a root prim. The OpenUSD schema expects a root prim (default prim to be authored) in most cases

![image](https://github.com/user-attachments/assets/021b7458-82ee-48d8-9617-e501b779d84f)

Child prims can then be added to the scene to create other composition arcs such as references and payloads:

![image](https://github.com/user-attachments/assets/9a294ee5-ab54-41f7-959e-c3a4dd59bbde)

Set the meat data for the root prim in the layer property editor. These settings will be dependant on the pipeline if assets are to be ingested into another scene

![image](https://github.com/user-attachments/assets/257beeb1-95bb-41d1-977e-95cd54359b6b)


Or

Add an existing usd file as a sub-layer:

![image](https://github.com/user-attachments/assets/05f191bd-cbe0-417b-bb0c-599d523a11ca)

The sublayer and it's contents can be viewed in the stage outliner:

![image](https://github.com/user-attachments/assets/219dcb34-43ba-4d32-948d-45a8b535475b)

