# Overview #
One of the most powerful features of VisualU is the player ability to change story and its path in the visual novel narrative.
This tutorial will show basic example of path choice and will explain scenario versioning.

> <img width="581" alt="Tree_structure" src="https://github.com/user-attachments/assets/b63e3b54-0484-4de7-9542-1609e26f9b3f">

## Setup ##
It is presumed that visual controller and scenario switching is already up. If not, check [tutorial on how to set it up[(https://github.com/Razdvizh/VisualU/wiki/Setting-up-a-Visual-Controller). 

### Data tables ###
First, create three data tables. First data table will be the starting one and it will also introduce choices. Second data table will be the first choice. Accordingly, third data table will be the second choice. Make sure to add some scenarios to them, too.

### Choice sprite ###
Next, let's create basic user interface sprite to add choice options to the scenario. Create a blueprint widget that derives from `Visual Sprite` class. Now, add a reference to the visual controller and set it to the valid instance, see the example below:

> ![image](https://github.com/user-attachments/assets/e1807c4e-632d-49c0-843f-a7b3a8f1a767)

Then, design the widget with buttons and text as you like, or look at the example below:

> ![image](https://github.com/user-attachments/assets/91eee163-3bfe-480d-85fd-e4929de107c8)

Finally, connect choice functionality to the buttons:

> ![image](https://github.com/user-attachments/assets/2eaa57a0-922d-41dd-8460-5a27f62416d7)

### Adding choice to scenario ###
Open the first data table and select any scenario in it. Then, add newly created choice sprite to the selected scenario. Don't forget to adjust position so that the sprite is visible on the screen. Check [this](https://github.com/Razdvizh/VisualU/wiki/Creating-basic-scenario) tutorial for more details on modifying scenarios. 

## Testing ##
Choice is ready to go! Test it in runtime and check [gameplay debugger](https://github.com/Razdvizh/VisualU/wiki/Gameplay-debugger) to see what happens internally.

## Visual versioning ##
[Visual versioning subsystem](https://razdvizh.github.io/VisualU/class_u_visual_versioning_subsystem.html) makes it possible to alter scenarios of a data table in runtime. Right now, this system is limited by two factors: altered data table will be chosen immediately after version is applied, which leads to all limitations of [RequestNode](https://razdvizh.github.io/VisualU/class_u_visual_controller.html#a3e1471d14ceb3108c7832a4c1ae7a1c0) function.
Check this modified choice sprite modified to alter one of the choices:
> ![image](https://github.com/user-attachments/assets/70fff0f6-f6b3-4d9d-ba43-98a76db2a609)

> ![image](https://github.com/user-attachments/assets/27b03b2c-d72d-4f96-910e-6927ddac844d)

Improved visual versioning is planned to be developed in the future.




