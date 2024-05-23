# <div align="center">VisualU Wiki</div> #

<p align="center">Welcome to the VisualU Wiki main page, here you can find useful information about VisualU, Unreal Engine plugin that brings core functionality for a widget-based visual novel game.</p>

## Overview ##

VisualU provides tangible API for both C++ and Blueprints that develops essential and most common parts of a visual novel game: scenes and their management, composition of sprites and advanced text interaction. However, VisualU lacks a lot of crucial features such as transitions between scenes, gallery of already seen visuals, etc. This is due to the plugin nature of the VisualU - implementation of features above would impose much stronger connection to the particular project than the plugin should have. That being said, the flexible organization of the plugin allows extensions such as the ones mentioned above, and brings no interference to the default Engine systems that you are likely to use when developing a visual novel: localization, widget composition, etc.

### Compatibility ###

It is planned that VisualU will be developed for the current latest version of Unreal Engine 5 and Unreal Engine 4.27.^
Plugin lacks support of networking environment, which due to the UI nature of VisualU, shouldn't be challenging to implement.

### Classes ###

Classes in the VisualU plugin can be categorized by three groups:

1. Formation classes<sup>[1]</sup>
   - [Visual Scene](https://razdvizh.github.io/VisualU/class_u_visual_scene.html)
   - [Scenario](https://razdvizh.github.io/VisualU/struct_f_scenario.html)
   - [Visual Sprite](https://razdvizh.github.io/VisualU/class_u_visual_sprite.html)
   - [Visual Choice](https://razdvizh.github.io/VisualU/class_u_visual_choice.html)
2. Visual classes<sup>[2]</sup>
   - [Visual Image](https://razdvizh.github.io/VisualU/class_u_visual_image.html)
        - [Slate version](https://razdvizh.github.io/VisualU/class_s_visual_image.html)
   - [Visual Text Block](https://razdvizh.github.io/VisualU/class_u_visual_text_block.html)
   - [Visual Socket](https://razdvizh.github.io/VisualU/class_u_visual_socket.html)
        - [Slate version](https://razdvizh.github.io/VisualU/class_s_visual_socket.html)
3. Utility classes<sup>[3]</sup>
   - [Module](https://razdvizh.github.io/VisualU/class_f_visual_u_module.html)
   - [VisualU Settings](https://razdvizh.github.io/VisualU/class_u_visual_u_settings.html)
   - Visual defaults
        - [Anchors](https://razdvizh.github.io/VisualU/struct_f_visual_anchors.html)
        - [Margin](https://razdvizh.github.io/VisualU/struct_f_visual_margin.html)

### Compatibility ###

Engine version: 5.3.^, Experimental: 4.27

VisualU is fully compatible with C++ and Blueprints.
VisualU requires built-in-engine Paper2D plugin. Make sure to enable it before you install the VisualU.

## What's next? ##

Check [VisualU API documentation](https://razdvizh.github.io/VisualU/index.html).
Check [Tutorials page](https://github.com/Razdvizh/VisualU/wiki/Tutorials) to get started with VisualU plugin.

#### Footnotes ####

> 1. manage the game play and provide structure for a visual novel game.
> 2. enhance appearance of visual novel and help assemble sprites.
> 3. define the plugin and its settings together with useful methods and constants.