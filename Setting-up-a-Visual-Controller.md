# Introduction #

Visual Controller is a core class that organizes scenarios and delegates visualization of their data.

## Instantiation ##

Visual controller is a `UObject` which outer must be `APlayerController`. It can be instantiated inline in the editor or by calling `NewObject` function. [Visual Controller Interface](https://razdvizh.github.io/VisualU/class_u_visual_controller_interface.html) can be implemented by class that owns or provides access to visual controller.

## Working with controller ##

Below is the list of common functions that are used to operate on visual controller:
- [Visualize](https://razdvizh.github.io/VisualU/class_u_visual_controller.html#a06472225b2f37f0075cb7eaa5fe4e3b8) 
  setups a renderer to display scenario data and see the effect of visual controller operations.
- Request [next](https://razdvizh.github.io/VisualU/class_u_visual_controller.html#a4aaaeac531eac3f43758068a1466f6fa)/[previous](https://razdvizh.github.io/VisualU/class_u_visual_controller.html#a2ff83c6c5a2be08d8e60e9bb44b4f5f0) scene
- Request [fast](https://razdvizh.github.io/VisualU/class_u_visual_controller.html#a73f18a387ab3a353edf5d9f21efc20e1)/[auto](https://razdvizh.github.io/VisualU/class_u_visual_controller.html#ad16598d1d1773f06888deed777bd8cb3) move
  enables visual controller modes that are commonly found in visual novels. Auto and fast move modes can be cancelled using corresponding functions.
- [Request scenario](https://razdvizh.github.io/VisualU/class_u_visual_controller.html#a2e543b6dfa6f2a1576160df04e4da292)
  requests previously "seen" scene. It work even when the scene is located in other data table. However, such scene request can succeed only on past scenes/nodes

## Requirements ##

For initialization, Visual Controller requires [First Data Table](https://razdvizh.github.io/VisualU/class_u_visual_u_settings.html#a8cdc1e64076400180b071bf18baa8d1f) to be set and filled with at least one [scenario](https://razdvizh.github.io/VisualU/struct_f_scenario.html), otherwise an assertion will be triggered.
