# Introduction
In addition to sprite and background animations, Visual Scene supports transition animations - special effects that are activated during change of scenes. This tutorial will explain how to use and create them.

## Transition material
All transition effects are UI materials. These materials are free from restrictions and can use whatever is applicable for material of User Interface Domain. VisualU provides material parameter node designated specifically for transition materials. `ME_TransitionParameter2D` is a texture 2D parameter node that represents either first (currently rendered) texture or second (that will be rendered after transition) texture. Current representation can be altered by checking `bIsSecondTransition` in the node details tab. It is impossible to rename it or change the parameter name, however its usage is not enforced and, in fact, can be replaced by regular texture 2D parameter node (this is highly discouraged!). Use the transition parameter node together with other parameters to create animation-driven transition material. Here is the example:
> 'Blending' is the scalar parameter that represents current state of animation: [0, 1]
> ![image](https://github.com/Razdvizh/VisualU/assets/114196034/ab76a1db-44c8-4360-9bf4-4e49b417746c)

## Transition animation

