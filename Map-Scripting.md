# Table of Contents

- [Welcome](#welcome)

  - [Getting Started](#getting-started)

- [Related Wiki Pages](#related-wiki-pages)

- [External Information Sources](#external-information-sources)


# Welcome

This guide will cover the introduction of setting up scripts on your Skater XL maps, that will then function in game. Although this is not directly supported in the games default map importer, both the [XL Menu Mod](https://skaterxl.mod.io/xlmenumod) and [Map Patch mod](https://skaterxl.mod.io/map-patch) allow us to use custom scripts in our maps. Although it may take a short while to become familiar with this process, the possibilities are quite literally endless with map scripts, and the surface has only barely been scratched so far with what can be accomplished.

## Getting Started

To set up any scripts for mapping, we need to install Visual Studio, which can [be found here.](https://visualstudio.microsoft.com/) Go through the installation process as you would normally for any program. When prompted with the screen asking what packages to install, select `.Net desktop development` (and check `Game Development with Unity` too, because why not.)

![image](https://user-images.githubusercontent.com/65366947/94349637-4227cc00-fffb-11ea-9cfd-005e567faf82.png) 

Once installed, go ahead and create a new project in VS

![image](https://user-images.githubusercontent.com/65366947/94349836-3c32ea80-fffd-11ea-985c-a40113fcb7ee.png)

## Creating a basic script

For this example, we will be making a script that opens and closes a UI menu. Even a script as simple as this can allow us to do very powerful things, as utilizing Unity's UI system alone opens up a large amount of possibilities. As you can see in the example below, I've started off by just creating a button. We will use a script to toggle this button on and off. (This is not a guide on using Unity's UI system, please refer to [official Unity documentation](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/index.html) or other online tutorials for this information.)

![image](https://user-images.githubusercontent.com/65366947/94349550-3091f480-fffa-11ea-826f-6e644dd8a49b.png)--

