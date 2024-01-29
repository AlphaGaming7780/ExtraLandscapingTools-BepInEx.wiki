Welcome to the ExtraLandscapingTools wiki!

> [!NOTE]
> This wiki is made for the 2.0 of ELT.

# Table of content
- Feature
  - [Custom Brush]()
  - [Custom Surface]()

# Feature
## Custom Brush
To add a custom brush to your game. Create a folder in the BepInEx/Plugins folder and name it `ExtraLandscapingTools_mods`. Inside this folder, create another folder and name it `CustomBrushes`. You can now add your custom brushes into the CustomBrushes folder. All custom brushes must be PNG format, with a transparent background.

## Custom Surfaces
To add a custom surface to your game. Create a folder in the BepInEx/Plugins folder and name it `ExtraLandscapingTools_mods`. Inside this folder, create another folder and name it `CustomSurfaces`. You can now create a new folder, this folder is the category of your surface, call it whatever you want. In the category folder you just create, create a new folder and name it with the name of your surface and in this folder you need to at least have `_BaseColorMap.png`, the other file : `_MaskMap.png`, `_NormalMap.png` and `icon.png` are optional.

I recommend you to use texture of 512×512 more is useless.

> [!NOTE]  
> The mod automatically resize the icon to 64x64 and if there is no `icon.png` in the folder, the mod create one using the `_BaseColorMap.png`.

You can also put a JSON file next to the PNG file, to control all the parameter of your surface. You can find examples of JSON in the [ELT-Surfaces](https://github.com/AlphaGaming7780/ELT-Surfaces) mod or if you want to see the game surface go [here](https://github.com/AlphaGaming7780/ExtraLandscapingTools/tree/DEV/ExempleJSONSurface).