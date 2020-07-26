# ![topheader](https://user-images.githubusercontent.com/65366947/88029978-87a5b580-caef-11ea-908a-5569585aaeb3.png)

# Table of Contents

- [Welcome](#welcome)
  - [Getting Started](#getting-started)
  - [Fixing Project](#fixing-project)
  - [Fixing Lighting](#fixing-lighting)
- [FAQ](#faq)
- [Related Wiki Pages](#related-wiki-pages)
- [External Information Sources](#external-information-sources)

# Welcome

This guide covers the basic steps required to upgrade a SkaterXL map from V3 to be functioning in the release 1.0 build. This guide does not cover any in depth steps that are different in the new version of unity we are now using, please refer to the other wiki pages or [external sources](#external-information-sources) that cover these topics. Check the [related pages](#related-wiki-pages) at the end for more info.

# Getting Started

Our first step in taking an existing project over to 1.0 is going to be upgrading to the correct version of Unity. SkaterXL currently uses Unity `2019.3.15f1`

Go to the [Unity Download Archive](https://unity3d.com/get-unity/download/archive) and download `2019.3.15f1`. 

![Unity Download Archive](https://user-images.githubusercontent.com/65366947/88030843-98a2f680-caf0-11ea-85ce-1ea750ad2fc3.png)

If you are not already using Unity Hub, now is a good time to start, as it makes upgrading projects far simpler. You can get that [here](https://unity3d.com/get-unity/download).

Once you have installed the new version of Unity, open your Unity Hub. Select your projects Unity version

![Select Version](https://user-images.githubusercontent.com/65366947/88025606-5e822680-cae9-11ea-84a9-c4377dbb5a2d.png)

In the dropdown menu, select `Unity 2019.3.15f1`

![image](https://user-images.githubusercontent.com/65366947/88025647-6d68d900-cae9-11ea-8a3c-de4f69ac530a.png)

Click the project now to open it as your normally would, this will lead to a prompt asking if you are sure you want to upgrade the project. Click `Confirm`

![Confirm](https://user-images.githubusercontent.com/65366947/88025684-79549b00-cae9-11ea-8895-cad7d41b3f66.png)

After a bit you will receive another prompt, select `Yes`

![YesPrompt](https://user-images.githubusercontent.com/65366947/88025692-7d80b880-cae9-11ea-9843-5a3c6c9418b2.png)

This will take some time, let unity run through its process. After a little while you'll be greeted by the new Unity 2019 HDRP Wizard. If you accidentally close this wizard it can be reopened through `Window > Render Pipeline > HD Render Pipeline Wizard` (at the bottom of the window drop down).

![HDRPWIzard](https://user-images.githubusercontent.com/65366947/88025706-82456c80-cae9-11ea-9761-799605b11945.png)

# Fixing Project

At this point the map is still a ways out from being fully fixed in game, we need to make some more adjustments to fix the lighting in game. You may notice on loading in to `Unity 2019.3.15f1` that your map is invisible. We can use the HDRP Wizard to quickly fix a lot of the HDRP assets in our project for the new version. 

Firstly, Populate/Reset the default resources folder

![HDRPPopulate](https://user-images.githubusercontent.com/65366947/88025720-870a2080-cae9-11ea-8595-a6dc09dbc968.png)

We can also run through and fix some other things quickly with the wizard. Click the `Fix` buttons until it's all green checkmarks.

Before | After
-------|-------
![HDRPFIx](https://user-images.githubusercontent.com/65366947/88025760-9ee1a480-cae9-11ea-994f-78d83eb83f00.png) | ![HDRPFixed](https://user-images.githubusercontent.com/65366947/88025812-bae54600-cae9-11ea-820c-c405026998bc.png)

Our map should no longer be invisible in the editor. 

# Fixing Lighting

The final and most important step we'll be covering is going to be fixing the lighting in our project. If you were to compile and load your map now, you'd have a grey stone looking map. This is due to the realtime GI we used in 2018 no longer being supported in 2019. A quick before continuing:

> If you have not set up *any* lighting for your map at this point, you should. I cannot comment on the success of this process if you have zero lighting properly set up on your map. Please refer to the wiki guide on [lighting] if you are new to this topic.

One thing that needs an initial manual fix is the Scene Settings Volume. Some of the features we used in 2018 are no longer supported, some stuff has been moved, etc.

Select your game object you are using for Scene Settings

![scenesettings](https://user-images.githubusercontent.com/65366947/88025728-8c676b00-cae9-11ea-819c-8543ec126121.png)

Remove the missing script references and the static light baking script

![scripts](https://user-images.githubusercontent.com/65366947/88025734-8ffaf200-cae9-11ea-9d45-e5122e6f762a.png)

Next we need to add an `Exposure` override to our volume

> This step will hopefully not be fully necessary for long, Kiwi is currently working on a fix for the map importer, but as of 7/21/20 this step is 100% required

![exposure](https://user-images.githubusercontent.com/65366947/88025741-938e7900-cae9-11ea-8299-1584324487c2.png)

This is a good time to read the editor log and fix any other errors that the Scene Settings object is causing. For instance, Procedural Sky is no longer fully supported, and it is recommended you replace it with a new component override. You can read up on more information on Volumes in 2019 [here.](https://docs.unity3d.com/Packages/com.unity.render-pipelines.high-definition@7.1/manual/Volumes.html)

Now locate your Scene Settings Profile asset by clicking it in the inspector, which will highlight it in your project window.

![SSProfile](https://user-images.githubusercontent.com/65366947/88025750-98532d00-cae9-11ea-9363-a8f6a9c95c3a.png)

Open your lighting tab and drag your Scene Settings Profile to the Profile slot at the top
> If you do not have a lighting tab you can open it by navigating to `Window > Rendering > Lighting Settings`

![LightingSet](https://user-images.githubusercontent.com/65366947/88025756-9be6b400-cae9-11ea-8238-b1e90b14c0da.png)

After adding the profile you will be able to set the Static Lighting Sky to the type of sky you would like to use for static light baking on your project. 

![StaticLight](https://user-images.githubusercontent.com/65366947/88025831-c173bd80-cae9-11ea-9f45-1d1603ca6733.png)

Now at the bottom of your lighting settings window you can click Generate Lighting. If your lighting is properly set up from your Unity 2018 project, then your map should be fully ready to be played in Skater XL 1.0


# FAQ

### All my meshes are invisible in the editor?
> Check the first step in [Fixing our Project](#fixing-our-project)

### Why is my map all grey?
> Try turning up the intensity of your lights

### My map loads to 100% and then hangs on black screen
> Add the Exposure component to your Scene Settings Volume

### None of my decals are working
> Fix currently unknown


# Related Wiki Pages

[Fixing Decals in 1.0]

# External Information Sources

[Learning the Unity High Definition RP](https://learn.unity.com/project/high-definition-render-pipeline-tutorials)

[Getting started with HDRP](https://unity.com/how-to/getting-started-high-definition-render-pipeline-hdrp-games)

[High Definition RP Manual](https://docs.unity3d.com/Packages/com.unity.render-pipelines.high-definition@7.3/manual/index.html)

[Unity User Manual](https://docs.unity3d.com/Manual/index.html)

## [Back to top](#)