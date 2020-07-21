![image](https://user-images.githubusercontent.com/65366947/88029978-87a5b580-caef-11ea-908a-5569585aaeb3.png)

This guide covers the basic steps required to upgrade a SkaterXL map from V3 to be functioning in the release 1.0 build. This guide does not cover any in depth steps that are different in the new version of unity we are now using, please refer to the other wiki pages that cover these topics. Check the [related pages](#related-wiki-pages) at the end for more info.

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

# Fixing Our Project

At this point the map is still a ways out from being fully fixed in game, we need to make some more adjustments to fix the lighting in game. You may notice on loading in to `Unity 2019.3.15f1` that your map is invisible. We can use the HDRP Wizard to quickly fix a lot of the HDRP assets in our project for the new version. 

Firstly, Populate/Reset the default resources folder

![HDRPPopulate](https://user-images.githubusercontent.com/65366947/88025720-870a2080-cae9-11ea-8595-a6dc09dbc968.png)

We can also run through and fix some other things quickly with the wizard. Click the `Fix` buttons until it's all green checkmarks.

Before | After
-------|-------
![HDRPFIx](https://user-images.githubusercontent.com/65366947/88025760-9ee1a480-cae9-11ea-994f-78d83eb83f00.png) | ![HDRPFixed](https://user-images.githubusercontent.com/65366947/88025812-bae54600-cae9-11ea-820c-c405026998bc.png)




### Related Wiki Pages
[Fixing Decals in 1.0]