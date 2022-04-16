:construction:

# Preparation
## Build / Installation
This plugin requires native libraries (e.g. `libmediapipe_c.so`, `mediapipe_c.dll`, `mediapipe_android.aar`, etc...) to work, but they are not included in the repository.\
If you've not built them yet, go to https://github.com/homuler/MediaPipeUnityPlugin/wiki/Installation-Guide first.

## Test
Before using the plugin in your project, it's strongly recommended that you check if it works in _this project_.

First, open `Assets/MediaPipeUnity/Samples/Scenes/Start Scene.unity`.
![test-start-scene](https://user-images.githubusercontent.com/4690128/163668701-730a1623-3914-4b23-bfaf-75030e12496a.png)

And play the scene.\
If you've built the plugin successfully, the Face Detection sample will start after a while.
![test-start-scene-2](https://user-images.githubusercontent.com/4690128/163668702-26357605-c1f2-4678-8fce-3adc258a9aa1.png)

## Import the plugin to your project
Once you've built the plugin, you can import it to your project.
Choose your favorite method from the following options.

### Build and import a unity package
1. Open this project
1. Click `Tools > Export Unitypackage`
   ![export-unity-package](https://user-images.githubusercontent.com/4690128/163669270-2d5365eb-eac1-46b1-aed5-83c28a377090.png)
   - `MediaPipeUnity.[version].unitypackage` file will be created at the project root.
     
1. Open your project
1. [Import the built package](https://docs.unity3d.com/Manual/AssetPackagesImport.html)

### Build and install a local tarball file
1. Install `npm` command
1. Build a tarball file
   ```sh
   cd Packages/com.github.homuler.mediapipe
   npm pack
   # com.github.homuler.mediapipe-[version].tgz will be created

   mv com.github.homuler.mediapipe-[version].tgz your/favorite/path
   ```
1. [Install the package from the tarball file](https://docs.unity3d.com/Manual/upm-ui-tarball.html)

### Install from a submodule
> :warning: Development with Git submodules tends to be a bit more complicated.

1. Add a submodule
   ```sh
   mkdir Submodules
   cd Submodules
   git submodule add https://github.com/homuler/MediaPipeUnityPlugin
   ```
1. Build the plugin
   ```
   cd MediaPipeUnityPlugin
   python build.py build ...
   ```
1. [Install the package from `Submodules/MediaPipeUnityPlugin/Packages/com.github.homuler.mediapipe`](https://docs.unity3d.com/Manual/upm-ui-local.html) 

# Tutorial

# Loading dependent assets

# Coordinate Transformation

# Annotate images

# Logging