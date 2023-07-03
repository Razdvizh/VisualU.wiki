# Introduction #

Internally, `FScenario` is a struct that represent a single row in the Data Table. Scenario describes a single scene or "frame" of the visual novel, while the Data Table represents an array of scenarios. Scenario is an intrusive data structure and **cannot** exist without being nested in the Data Table. 

## Data Table asset ##

So, it is not meant to create scenario without creating a Data Table first. In editor, Content Browser->Right Click->Miscellaneous->Data Table.

> Select Scenario in the Select Row Structure prompt

![image](https://github.com/Razdvizh/VisualU/assets/114196034/8e12141f-c884-4a47-91c9-b02179356127)

> In the Data Table

![image](https://github.com/Razdvizh/VisualU/assets/114196034/0a615b66-2ddf-43da-bd19-49d6805d7d7d)

## Import data ##

It is possible to create a Data Table asset from CSV or JSON that resembles Scenario struct. Here is explanatory, importable sample JSON:

```
[
  {
    "Name": "1",
    "Author": "String",
    "Line": "String",
    "Music": "ObjectRef",
    "BackgroundArt": "ObjectRef",
    "SpritesParams": [
      {
        "SpriteClass": "ObjectRef",
        "Anchors": {
          "Minimum": {"X": 0, "Y": 0},
          "Maximum": {"X": 0, "Y": 0}
        },
        "Position": {
          "X": 0,
          "Y": 0
        },
        "ZOrder": 0,
        "SpriteInfo": [
          {
            "Expression": "ObjectRef",
            "ColorAndOpacity": {
              "R": 0,
              "B": 0,
              "G": 0,
              "A": 0
            },
            "DesiredScale": {
              "X": 0,
              "Y": 0
            },
            "MirrorScale": {
              "X": 0,
              "Y": 0
            },
            "bAnimate": false,
            "FrameIndex": 0
          }
        ]
      }
    ]
  }
]
```