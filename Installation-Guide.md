## Installation Guide

Run commands at the project root if not specified otherwise.\
Also note that you need to build native libraries for Desktop CPU or GPU to run this plugin on UnityEditor.

As long as Docker is available on your environment, Docker is always preferable.\
Docker is only used to build native libraries, not at runtime, so there is no impact on performance.

- [Docker for Linux](#docker-for-linux)
- [Linux](#linux)
- [Docker for Windows](#docker-for-windows)
- [Windows](#windows)
- [macOS](#macOS)

### Docker for Linux

**ATTENTION!**: If your GNU libc version does not match the version of it in the container, built libraries don't work on your machine probably.

1. Build a Docker image

   ```sh
   docker build -t mediapipe_unity:latest . -f docker/linux/x86_64/Dockerfile

   # Above command may fail depending on glibc version installed to your host machine.
   # cf. https://serverfault.com/questions/1052963/pacman-doesnt-work-in-docker-image
   #
   # In that case, apply a patch.
   #
   #   git apply docker/linux/x86_64/glibc.patch

   # You can specify MIRROR_COUNTRY to increase download speed
   docker build --build-arg RANKMIRROS=true --build-arg MIRROR_COUNTRY=FR,GB -t mediapipe_unity:latest . -f docker/linux/x86_64/Dockerfile
   ```

1. Run a Docker container

   ```sh
   # Run with `Packages` directory mounted to the container
   docker run \
       --mount type=bind,src=$PWD/Packages,dst=/home/mediapipe/Packages \
       --mount type=bind,src=$PWD/Assets,dst=/home/mediapipe/Assets \
       -it mediapipe_unity:latest
   ```

1. Run [build command](#build-command) inside the container

   ```sh
   # Build native libraries for Desktop CPU.
   # Note that you need to specify `--opencv=cmake`, because OpenCV is not installed to the container.
   python build.py build --desktop cpu --opencv=cmake -v

   # Build native libraries for Desktop GPU and Android
   python build.py build --desktop gpu --android arm64 --opencv=cmake -v
   ```

If the command finishes successfully, required files will be installed to your host machine.

### Linux

1. (Optional) Install OpenCV and FFmpeg\
   You can skip this if you plan to build OpenCV with MediaPipe (see [Build Command](https://github.com/homuler/MediaPipeUnityPlugin#build-command) for more details).

   By default, it is assumed that OpenCV 3 is installed under `/usr` (e.g. `/usr/lib/libopencv_core.so`).\
   If your version or path is different, please edit [third_party/opencv_linux.BUILD](https://github.com/homuler/MediaPipeUnityPlugin/blob/master/third_party/opencv_linux.BUILD) and [WORKSPACE](https://github.com/homuler/MediaPipeUnityPlugin/blob/master/WORKSPACE).

   For example, if you use ArchLinux and [opencv3-opt](https://aur.archlinux.org/packages/opencv3-opt/), OpenCV 3 is installed under `/opt/opencv3`.\
   In this case, your `WORKSPACE` will look like this.

   ```starlark
   new_local_repository(
       name = "linux_opencv",
       build_file = "@//third_party:opencv_linux.BUILD",
       path = "/opt/opencv3",
   )
   ```

   On the other hand, if you use Ubuntu, probably OpenCV's shared libraries is installed under `/usr/lib/x86_64-linux-gnu/`.\
   In that case, your `opencv_linux.BUILD` would be like this.

   ```starlark
   cc_library(
       name = "opencv",
       srcs = glob(
           [
               "lib/x86_64-linux-gnu/libopencv_core.so",
               "lib/x86_64-linux-gnu/libopencv_calib3d.so",
               "lib/x86_64-linux-gnu/libopencv_features2d.so",
               "lib/x86_64-linux-gnu/libopencv_highgui.so",
               "lib/x86_64-linux-gnu/libopencv_imgcodecs.so",
               "lib/x86_64-linux-gnu/libopencv_imgproc.so",
               "lib/x86_64-linux-gnu/libopencv_video.so",
               "lib/x86_64-linux-gnu/libopencv_videoio.so",
           ],
       ),
       ...
   )
   ```

1. Install Bazelisk and NuGet, and ensure you can run them

   ```sh
   bazel --version
   nuget
   ```

1. Install numpy

   ```sh
   pip install numpy --user

   # or
   # pip3 install numpy --user
   ```

1. (Optional) Install Android SDK and Android NDK, and set environment variables

   ```sh
   # bash
   export ANDROID_HOME=/path/to/SDK
   # ATTENTION!: Currently Bazel does not support NDK r22, so use NDK r21 instead.
   export ANDROID_NDK_HOME=/path/to/ndk/21.4.7075529
   ```

1. Run [build command](#build-command)

### Docker for Windows

#### Desktop/UnityEditor

1. Switch to windows containers

   Note that Hyper-V backend is required (that is, Windows 10 Home is not supported).

1. Build a Docker image

   ```bat
   docker build -t mediapipe_unity:windows . -f docker/windows/x86_64/Dockerfile
   ```

   This process will hang when MSYS2 is being installed.\
   If this issue occurs, remove `C:\ProgramData\Docker\tmp\hcs*\Files\$Recycle.Bin\` manually (hcs\* is random name).\
   cf. https://github.com/docker/for-win/issues/8910

1. Run a Docker container

   ```bat
   Rem Run with `Packages` directory mounted to the container
   Rem Specify `--cpus` and `--memory` options according to your machine.
   docker run --cpus=8 --memory=12g ^
       --mount type=bind,src=%CD%\Packages,dst=C:\mediapipe\Packages ^
       --mount type=bind,src=%CD%\Assets,dst=C:\mediapipe\Assets ^
       -it mediapipe_unity:windows
   ```

1. (Experimental) If you'd like to build native libraries for Android, apply a patch to bazel.

   ```bat
   Rem Run inside the container

   git clone https://github.com/bazelbuild/bazel.git C:\bazel
   cd C:\bazel
   git checkout 4.2.1
   git apply ..\mediapipe\third_party\bazel_android_fixes.diff
   bazel --output_user_root=C:\_bzl build //src:bazel.exe
   cp bazel-bin\src\bazel.exe C:\bin
   cd C:\mediapipe
   ```

1. Run [build command](#build-command) inside the container
   ```bat
   python build.py build --desktop cpu --opencv=cmake -v
   ```

If the command finishes successfully, required files will be installed to your host machine.

#### Android

1. Switch to Linux containers

   Note that you cannot build native libraries for Desktop with Linux containers.

1. Build a Docker image

   ```bat
   Rem You may skip applying a patch depending on your machine settings.
   Rem See https://serverfault.com/questions/1052963/pacman-doesnt-work-in-docker-image for more details.
   git apply docker/linux/x86_64/pacman.patch

   docker build -t mediapipe_unity:linux . -f docker/linux/x86_64/Dockerfile
   ```

1. Run a Docker container

   ```bat
   Rem Run with `Packages` directory mounted to the container
   Rem Specify `--cpus` and `--memory` options according to your machine.
   docker run --cpus=16 --memory=8g ^
       --mount type=bind,src=%CD%\Packages,dst=/home/mediapipe/Packages ^
       --mount type=bind,src=%CD%\Assets,dst=/home/mediapipe/Assets ^
       -it mediapipe_unity:linux
   ```

1. Run [build command](#build-command) inside the container
   ```sh
   python build.py build --android arm64 -v
   ```

If the command finishes successfully, required files will be installed to your host machine.

### Windows

#### Desktop/UnityEditor

1. Follow [mediapipe's installation guide](https://google.github.io/mediapipe/getting_started/install.html#installing-on-windows) and
   install MSYS2, Python, Visual C++ Build Tools 2019, WinSDK and Bazel (step1 ~ step6).

1. (Optional) Install Opencv

   By default, it is assumed that OpenCV 3.4.16 is installed under `C:\opencv`.\
   If your version or path is different, please edit [third_party/opencv_windows.BUILD](https://github.com/homuler/MediaPipeUnityPlugin/blob/master/third_party/opencv_windows.BUILD) and [WORKSPACE](https://github.com/homuler/MediaPipeUnityPlugin/blob/master/WORKSPACE).

1. Install NuGet, and ensure you can run them

   ```sh
   bazel --version
   nuget
   ```

1. Install numpy

   ```bat
   pip install numpy --user
   ```

1. Set `PYTHON_BIN_PATH`

   ```bat
   set PYTHON_BIN_PATH=C:\path\to\python.exe
   ```

   When the path includes space characters (e.g. `C:\Program Files\Python39\python.exe`), it's reported that build command will fail.\
   In that case, install python to another directory as a workaround (it's unnecessary to set the path to `%PATH%`, but don't forget to install numpy for the new Python).

1. Run [build command](#build-command)
   ```bat
   python build.py build --desktop cpu --opencv=cmake -v
   Rem or if you'd like to use local OpenCV
   python build.py build --desktop cpu --include_opencv_libs -v
   ```

#### Android

You cannot build native libraries for Android on Windows 10, so use [Docker for Windows](https://github.com/homuler/MediaPipeUnityPlugin#android) instead.

### macOS

1. Install [Homebrew](https://brew.sh)

1. (Optional) Install OpenCV 3 and FFmpeg
   You can skip this if you plan to build OpenCV with MediaPipe (see [Build Command](https://github.com/homuler/MediaPipeUnityPlugin#build-command) for more details).
   Note that you need to install Xcode in this case.

   ```sh
   brew install opencv@3
   brew uninstall --ignore-dependencies glog
   ```

1. Install Python

   ```sh
   brew install python

   # Python version must be >= 3.9.0
   sudo ln -s -f /usr/local/bin/python3.9 /usr/local/bin/python
   pip3 install --user six numpy
   ```

1. Install Bazelisk and NuGet

   ```sh
   brew install bazelisk
   # Note that you need to specify bazel version if you'd like to build for iOS
   # See https://github.com/bazelbuild/bazelisk for more details.
   #
   #  e.g. export USE_BAZEL_VERSION=3.7.2

   brew install nuget
   ```

1. (Optional) Install Xcode

1. (Optional) If you'd like to build for iOS, open [`mediapipe_api/objc/BUILD`](https://github.com/homuler/MediaPipeUnityPlugin/blob/master/mediapipe_api/objc/BUILD#L29) and modify `bundle_id`.

1. (Optional) Install Android SDK and Android NDK, and set environment variables

   ```sh
   export ANDROID_HOME=/path/to/SDK
   # ATTENTION!: Currently Bazel does not support NDK r22, so use NDK r21 instead.
   export ANDROID_NDK_HOME=/path/to/ndk/21.4.7075529
   ```

1. Run [build command](#build-command)
