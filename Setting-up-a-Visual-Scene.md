# Introduction #

Visual Scene must be treated as any other `UUserWidget` with one important exception. This tutorial will show instantiation and possible forms of the Visual Scene.

## Instantiation ##

Visual scene can be constructed and added to the viewport as any other `UUserWidget`. In contrary, Visual Scene is meant to be used as singleton object - only one instance should exist per each level or game. However, singleton pattern is not enforced and, technically, VisualU [formation classes](https://github.com/Razdvizh/VisualU/wiki#classes) allow more than one Visual Scene, but it is dangerous because some methods will have undefined behavior.

> Sample program showing instantiation and visualization of the Visual Scene
![image](https://github.com/Razdvizh/VisualU/assets/114196034/ad6b22df-81de-4bd2-8fe7-e44e836709e8)

## Blueprints ##

VisualU plugin and all of its classes are fully compatible with Blueprints. It is safe to create and use blueprint version of Visual Scene.
**Important: do not add any widgets to the widget tree of the Visual Scene, whether it is a C++ or a blueprint class.** Besides that exception, any other features such as event graph or variables would work as intended.

## Requirements ##

Once constructed, Visual Scene requires [First Data Table](https://razdvizh.github.io/VisualU/class_u_visual_u_settings.html#a8cdc1e64076400180b071bf18baa8d1f) to be set and filled with at least one [scenario](https://razdvizh.github.io/VisualU/struct_f_scenario.html), otherwise an assertion will be triggered.
