# Introduction #

This tutorial will show process of creation and all aspects of the Visual Sprite. Visual Sprite, as its name hints, represents a sprite of a visual novel game. The most common example would be a character, but it can be anything that appears on the screen: interactable object, visual enhancement, etc. Applications of Visual Sprite are limited to the applications of User Widget. 

## Setup ##

First, let's create a blueprint widget that derives from Visual Sprite:

![image](https://github.com/Razdvizh/VisualU/assets/114196034/259c4e1d-a6ff-409d-817b-c3b68a977447)

Now the widget itself can be assembled. There is no limitations here - sprite could be built with any combination of widgets, although the usage of dedicated [Visual Image class](https://razdvizh.github.io/VisualU/class_u_visual_image.html) is preferred. For example, let's create a classic character with two Visual Images for body and face expression. Those can be altered by each Scenario independently.

> Character's widget hierarchy

![image](https://github.com/Razdvizh/VisualU/assets/114196034/f60e557f-dc4f-4ea8-a148-86a73591dcf0)

* **Overlay** serves as main panel widget
* **Vertical Box** provides layout for Visual Images
* **Body** represents the humanoid body of the character
* **Visual Socket** helps with different resolutions of the face expression flipbook
* **Expression** represents the face expression or emotion of the character

### Configuration ### 

Visual Images must be left as-is because their content would be applied dynamically through Visual Scene. That being said, it is fine to test different flipbooks as long as they will be eventually removed.

> Visual Socket

![image](https://github.com/Razdvizh/VisualU/assets/114196034/94b8e87b-733c-42e0-bf6a-6b7b8770632c)

Image desired position represents a pixel to which the center of child Visual Image (**Expression** in this case) will be attached. This is useful in cases where such expressions have different resolutions and need offset to stay in the desired place. Image desired position works only with Visual Images, while the Socket Offset can be used with any widget.