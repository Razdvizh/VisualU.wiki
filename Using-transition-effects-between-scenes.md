# Introduction
In addition to sprite and background animations, Visual Scene supports transition animations - special effects that are activated during change of scenes. At the moment, transition animation only affects background of the scene. This tutorial will explain how to use and create them. 

## Setup
### Transition material
All transition effects are UI materials. These materials are free from restrictions and can use whatever is applicable for material of User Interface Domain. VisualU provides material parameter node designated specifically for transition materials. `ME_TransitionParameter2D` is a texture 2D parameter node that represents either first (currently rendered) texture or second (that will be rendered after transition) texture. Current representation can be altered by checking `bIsSecondTransition` in the node details tab. It is impossible to rename it or change the parameter name, however its usage is not enforced and, in fact, can be replaced by regular texture 2D parameter node (this is highly discouraged!). Use the transition parameter node together with other parameters to create animation-driven transition material. Here is the example:
> 'Blending' is the scalar parameter that represents current state of animation: [0, 1]
> ![image](https://github.com/Razdvizh/VisualU/assets/114196034/ab76a1db-44c8-4360-9bf4-4e49b417746c)

### Transition animation
Visual Scene uses special widget animation named `Transition` to represent the state of the transition between scenes. Animation must (if usage of transitions is desired) be created in the blueprint and has the exact name as above: `Transition`. Animation at the beginning of its track represents current scene, at its end - next scene. It may have any duration, key frames can change any values.

### Scenario
Scenario has structure called `FBackground` for the background flipbook itself and the transition material. Scenario with transition material has the first, or starting background in the transition, while the next scenario doesn't need a transition material to be transitioned to. 

## Usage
### Calling transition
With everything ready, transition can be started by calling `TransitionToNextScene`. Make sure to check that current scenario has transition material set Here is an example setup for Visual Scene blueprint:
> ![image](https://github.com/Razdvizh/VisualU/assets/114196034/6fae035d-e887-4a82-83bd-2a4a36c74e27)
### After transition
That's it! Code above is sufficient and doesn't require any cleanup or reset

<!-- ADD CONTENT -->


