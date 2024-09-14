# <div align="center">VisualU Wiki</div> #

<p align="center">Welcome to the VisualU Wiki main page, here you can find useful information about VisualU, Unreal Engine plugin that brings core functionality for a widget-based visual novel narrative.</p>

## Overview ##

VisualU provides tangible API for both C++ and Blueprints that brings essential and most common parts of a visual novel narrative: scenes and their management, narrative flow control and composition of sprites. However, VisualU lacks a lot of crucial features such as gallery of already seen visuals, scene log, etc. This is due to the fact that VisualU isn't a visual novel framework. Plugin aims to integrate **narrative** style of visual novels to any kind of project. That being said, the flexible organization of the plugin gives room for features mentioned above, and brings no interference to the default Engine systems that you are likely to use when developing a visual novel game: localization, widget composition, etc.

All artwork (with exception of technical images) is AI generated.

### Classes ###

Classes in the VisualU plugin can be categorized by three groups:

1. Core classes<sup>[1]</sup>
   - [Visual Controller](https://razdvizh.github.io/VisualU/class_u_visual_controller.html)   
   - [Visual Renderer](https://razdvizh.github.io/VisualU/class_u_visual_renderer.html)
   - [Scenario](https://razdvizh.github.io/VisualU/struct_f_scenario.html)
2. Visual classes<sup>[2]</sup>
   - [Visual Image](https://razdvizh.github.io/VisualU/class_u_visual_image.html)
        - [Slate version](https://razdvizh.github.io/VisualU/class_s_visual_image.html)
   - [Visual Text Block](https://razdvizh.github.io/VisualU/class_u_visual_text_block.html)
   - [Visual Socket](https://razdvizh.github.io/VisualU/class_u_visual_socket.html)
        - [Slate version](https://razdvizh.github.io/VisualU/class_s_visual_socket.html)
3. Utility classes<sup>[3]</sup>
   - [Module](https://razdvizh.github.io/VisualU/class_f_visual_u_module.html)
   - [VisualU Settings](https://razdvizh.github.io/VisualU/class_u_visual_u_settings.html)
   - [VisualU Blueprint Statics](https://razdvizh.github.io/VisualU/class_u_visual_u_blueprint_statics.html)
   - Visual defaults
        - [Anchors](https://razdvizh.github.io/VisualU/struct_f_visual_anchors.html)
        - [Margin](https://razdvizh.github.io/VisualU/struct_f_visual_margin.html)

### Compatibility ###

Engine version: 5.3.^

VisualU is fully compatible with C++ and Blueprints.
VisualU requires built-in-engine Paper2D plugin. Make sure to enable it before you install the VisualU.

It is planned that VisualU will be developed for the current latest version of Unreal Engine 5 and Unreal Engine 4.27.^
Currently, only Unreal Engine 5.3 is supported, although not much work is required to make the plugin compatible with other
versions of Unreal Engine 5.

Plugin lacks replication and networking support, which due to the UI nature of VisualU, shouldn't be challenging to implement.

## What's next? ##

Check [VisualU API documentation](https://razdvizh.github.io/VisualU/index.html).
Check [Tutorials page](https://github.com/Razdvizh/VisualU/wiki/Tutorials) to get started with VisualU plugin.

#### Footnotes ####

> 1. organize and visualize data to create visual novel narrative.
> 2. enhance appearance and customization of visualized data.
> 3. configure global settings and supply useful functions.