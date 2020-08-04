# Table of Contents

- [Welcome](#welcome)

  - [Installation](#installation)

  - [Overview](#overview)

- [FAQ](#faq)

- [Related Wiki Pages](#related-wiki-pages)

- [External Information Sources](#external-information-sources)

# Welcome

This guide will serve as a detailed documentation source for, as well as offering a beginners guide to, using the SXL Map Tools package, commonly known as Bill's Tools. The SXL Map Tools package is a tool suite designed by [Bill](https://github.com/billowper) to help optimize spline generation without any paid plugins. It is important to keep two things in mind when using this tool suite: 

1. It is constantly under development. Just like most other things SXL modding related, these tools are a volunteer project and always evolving. Remember to keep an eye out for updates. We will try to keep this wiki fully updated as often as possible, but it is likely that the documentation here may lag behind by a few days.

1. Bill's Tools splines simply semi-automate the Hondunes spline method. Although widely considered a different spline method, the rules of Hondunes still apply when working with this tool suite.

## Installation

Installation of the SXL Map Tools package is quite straight forward. Before moving forward on installing the tool pack into an existing project, it is worth noting that there is a [template project](https://github.com/billowper/SXL-Template-Project) available. This comes with all layers, tags, and the full tool suite installed without the need for the user to set any of it up. If you are starting a new project, it is *highly* recommended to use this template as long as you want to use the SXL Map Tools package. 

Before installing the package, install [Git](https://git-scm.com/downloads) for your appropriate OS. Git is an open source version control system, that you should already have installed for [versioning your project].

To begin installation in Unity, go to `Window > Package Manager`

![image](https://user-images.githubusercontent.com/65366947/89214085-05030880-d57b-11ea-9f84-6a7e38f5d3f8.png)

Next, click the `+` dropdown in the top left corner of the Package Manager window and select `Add package from GIT URL`

![image](https://user-images.githubusercontent.com/65366947/89214508-ca4da000-d57b-11ea-8778-6ac4f5005493.png)

Paste this URL: `https://github.com/billowper/SXL-Map-Tools.git`

Now simply wait for the package to finish installing.

## Overview

Very quickly, we will take a look at the over all parts and pieces that this tool suite is comprised of, what it offers mappers, and giving a brief overview of an efficient workflow with the SXL Map Tools. Although most commonly used for its efficient spline construction workflow, it offers a handful of other functionalities which all mappers can take advantage of. Due to this versatility of the tool, it is recommended to use on all SXL projects.

### Top Bar

Once the plugin has been installed, a new tab will appear in the top bar called `SXL`, this is where the tools menu can be found.

![image](https://user-images.githubusercontent.com/65366947/89322489-1f032080-d639-11ea-8a84-4225bdc3efb6.png)

`Quick Export` - This option allows for an easy export, the tool will automatically prep the currently active scene before exporting it, using the current export settings.

`Test Export Process` - Runs the functions to relocate spline objects to their required hierarchy 

`Add Grind Surface` / `Shift + G` - Adds a `Grind Surface` component to the selected object

`Tools Window` - Opens the full SXL Map Tools window. Recommended to open this and attach it somewhere in your editor

`Place Player Scale Reference at Cursor` / `Ctrl + G` - Places an editor only scale reference at the current location of mouse cursor. Use the hotkey for this

# FAQ

### How do I add coping with Bill's Tools?

> As of the current SXL version, v1.0.1.2, there is no way to create coping grinds without Dreamteck. This is due to a core function of the map importer code, and there is no known workaround.