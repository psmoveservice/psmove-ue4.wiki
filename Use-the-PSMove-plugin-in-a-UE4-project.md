## Prerequisites

You will need an IDE that works with UE4. In Mac this is XCode (use App Store), in Windows this is [Visual Studio](https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx).

If you wish to use Git to stay synchronized with this repository then you will need to install Git too. This is optional and instead you may download the Plugin in zip form (see **Notes** below). I leave it up to you to learn about Git if you so choose.

You need the Unreal Editor (click on Get Unreal on [this page](https://www.unrealengine.com/what-is-unreal-engine-4)). These instructions were tested with version 4.8.1

**NOTE**: As of right now this plugin requires some changes to the UE4 editor that have not been merged upstream. That means you have to download and build my branch of the UnrealEngine. `git clone -b ihmd_baseOffset_promoted --single-branch https://github.com/cboulay/UnrealEngine.git`. Then follow the instructions in the [README](https://github.com/cboulay/UnrealEngine.git) to setup your build.

## Installing the plugin in a new project

If you already have a C++-based project, skip to step 3.

1. Launch the Unreal Editor
    * I typically do it from the "Epic Games Launcher"
1. Create a New Project (1)
    * It must be a C++ project (2)
    * Use the "Basic Code" template (3)
    * No Starter Content (4)
    * Make a note of where it is storing the project (5). e.g., `C:\Users\<username>\Documents\Unreal Projects\MyProject`
    * Create the project (6)
    * This will probably open the IDE (Visual Studio for Windows, XCode for Mac) and the editor.
    * ![New project](https://github.com/cboulay/psmove-ue4/blob/master/wiki_pics/NewProject.PNG)
1. Close the IDE (and save changes if asked).
1. Add the plugin
    * In your project directory (noted above), add a 'Plugins' folder. e.g., `C:\Users\<username>Documents\Unreal Projects\MyProject\Plugins`
    * Download this repository into the Plugins folder. Rename the folder created from this repository as 'PSMovePlugin'. See **Notes** below.
1. Refresh your code project.
    * In Windows, close the editor. In the project folder, right click on the `<projectname>.uproject` file (e.g., `C:\Users\<username>\Documents\Unreal Projects\MyProject\MyProject.uproject`) and choose "Generate Visual Studio Project files".
    * In Mac, still in the editor, click on File->"Refresh XCode Project"
    * In Mac, close the editor.
1. Build the project.
    * Open the project in the IDE (Windows: double-click on (e.g.) MyProject.sln).
    * Set the build target to Desktop>DevelopmentEditor
    * Build & Debug the project (Windows: Press F5). This will launch the debug editor.

Assuming the project builds correctly, it should no longer be necessary to build and debug the project, unless you are making changes to C++ code.

## Setting the PSMove component in the editor

For example, using the default blank project...

* Create a cube
    * Scale it to about 0.05, 0.2, 0.03
    * Make the cube movable
* To the cube, add a PSMove component.
    * Click on the green `+Add Component` button, type PSMove to search for it, then select the PSMove component.
    * At this point, you can click on the added PSMove component to specify the PSMove ID (controller number), otherwise you can do it from Blueprints later.
* Make sure both the PSMove controller and the PSEye camera are on, and the PSMove controller is in view of the camera.
* When the Cube is selected, click on the Blueprint/Add Script button.
    * At this point, the camera will turn on and the controller will flash.
* Edit the blueprint as in the image below
    * Click the `Event Graph` tab.
    * On the left of the blueprint editor, click on the PSMove component to select it.
    * On the right of the blueprint editor, click on the + next to the event you want to use, e.g., On Data Updated event.
    * Create a node for Set Actor Location and Rotation
    * Connect the event Location to the Actor Location, and the event Rotation to the Actor Rotation. Also wire up the execution points.
    * I recommend setting the offset around +5, 0, -5. Then, when using an HMD, reset when the sphere is on the bottom middle face of the HMD.
* Compile, save, Play!

![BP example](https://github.com/cboulay/psmove-ue4/blob/master/wiki_pics/bp.png)


## Notes

### Getting the plugin files into your project

Two options:

1. Use git
    * In a console window in the Plugins folder, run `git clone https://github.com/cboulay/psmove-ue4.git`
    * Rename the folder. Mac/Linux: `mv psmove-ue4 PSMovePlugin`; Windows: `rename psmove-ue4 PSMovePlugin`
2. Download the zip
    * At the bottom of the right column in the main [repository page](https://github.com/cboulay/psmove-ue4) there is a button to "Download ZIP". Click on that and download the file somewhere.
    * Extract the 'psmove-ue4-master' folder into your project\Plugins\ directory.
    * Rename the folder to `PSMovePlugin`.
    * See below example.

![Project and plugin folders](https://github.com/cboulay/psmove-ue4/blob/master/wiki_pics/Folders.PNG)