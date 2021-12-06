This repository does not contain required libraries (e.g. `libmediapipe_c.so`, `Google.Protobuf.dll`, etc), so you need to build them first.\
Note that the libraries that can be built differ depending on your environment.

# Supported Platforms
|    Target Platform     | Editor | Linux (x86_64) | macOS (x86_64) | macOS (ARM64) | Windows (x86_64) | Android | iOS | WebGL |
| :--------------------: | :----: | :------------: | :------------: | :-----------: | :--------------: | :-----: | :-: | :---: |
| Linux (AMD64)          |   ✅   |      ✅        |                |               |                  |   ✅    |     |       |
| Intel Mac              |   ✅   |                |       ✅       |               |                  |   ✅    | ✅  |       |
| M1 Mac                 |   ✅   |                |                |      ✅       |                  |   ✅    | ✅  |       |
| Windows 10 (AMD64) *1  |   ✅   |      ✅        |                |               |        ✅        |   ✅    |     |       |

*1 Windows 11 will be OK, too.

From now on, run commands at the project root if not specified otherwise.

- [Linux](#linux)
   - [Docker](#docker)
   - [Host](#host)

## Linux

**ATTENTION!**: If GNU libc version in the target machine is less than the version of it in the machine where `libmediapipe_c.so` (a native library for Linux) is built, `libmediapipe_c.so` won't work.\
For the same reason, if your host OS is Ubuntu 18.04, you cannot use Docker *2, whose images are based on Arch Linux or Ubuntu 20.04.

*2 Of course you can still use Docker, but you need to write `Dockerfile` by yourself.

### Docker

1. Install Docker

   Make sure you can run `docker` command without using `sudo`.

1. Build a Docker image

   There are two Dockerfiles, based on Arch Linux and Ubuntu 20.04 images respectively, so use whichever you prefer.

   - Arch Linux image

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
   - Ubuntu 20.04 image

      ```
      docker build -t mediapipe_unity:latest . -f docker/linux/x86_64/Dockerfile.ubuntu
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
   # Note that you need to specify `--opencv cmake`, because OpenCV is not installed to the container.
   python build.py build --desktop cpu --opencv cmake -v

   # Build native libraries for Desktop GPU and Android
   python build.py build --desktop gpu --android arm64 --opencv cmake -v
   ```

If the command finishes successfully, required files will be installed to your host machine.

### Host

If your GNU libc version in the target machine is compatible with it in the container, always use [Docker](#docker).\
Otherwise, please go on.

1. (Optional) If you'd like to link OpenCV dynamically, install OpenCV.\
   Skip this step if you want to link OpenCV statically.

   By default, it is assumed that OpenCV 3 is installed under `/usr/lib` (e.g. `/usr/lib/libopencv_core.so`).\
   If your version or path is different, you need to edit [third_party/opencv_linux.BUILD](https://github.com/homuler/MediaPipeUnityPlugin/blob/master/third_party/opencv_linux.BUILD) and [WORKSPACE](https://github.com/homuler/MediaPipeUnityPlugin/blob/master/WORKSPACE).

   - Installation path is different

      If you use Ubuntu, probably OpenCV's shared libraries is installed under `/usr/lib/x86_64-linux-gnu/`.
      In this case, your `WORKSPACE` file would be like this:

      ```starlark
      new_local_repository(
          name = "linux_opencv",
          build_file = "@//third_party:opencv_linux.BUILD",
          path = "/usr/lib/x86_64-linux-gnu",
      )
      ```

   - OpenCV 4

      Edit `third_party/opencv_linux.BUILD` like this.

      ```starlark
      cc_library(
          name = "opencv",
          ...
          hdrs = glob([
              # For OpenCV 3.x
              # "include/opencv2/**/*.h*",
              # For OpenCV 4.x
              "include/opencv4/opencv2/**/*.h*",
          ]),
          includes = [
              # For OpenCV 3.x
              # "include/",
              # For OpenCV 4.x
              "include/opencv4/",
          ],
          ...
     )
     ```

1. Install [Bazelisk](https://github.com/bazelbuild/bazelisk#installation) and [NuGet](https://docs.microsoft.com/en-us/nuget/install-nuget-client-tools#nugetexe-cli), and ensure you can run them.

   ```sh
   bazel --version
   nuget
   ```

1. Install Python

   If your Python version is **not 3.9.x**, install it here in your favorite way.
   
   ```sh
   python --version
   # Python 3.9.x
   ```

1. Install numpy

   ```sh
   pip install numpy --user

   # or
   # pip3 install numpy --user
   ```

1. (For Android) [Install Android SDK and Android NDK](#android-configuration)

1. Run [build command](#build-command)

## macOS

### Intel Mac
1. Install [Homebrew](https://brew.sh)

1. Install OpenCV 3.

   It's essentially an optional step, but if you'd like to build libraries for iOS, it's necessary because of a bug.

   ```sh
   brew install opencv@3
   brew uninstall --ignore-dependencies glog
   ```

1. Install Python and numpy

   If your Python version is **not 3.9.x**, install it here in your favorite way.

   ```sh
   brew install python

   # Python version must be >= 3.9.0 and < 3.10.0
   sudo ln -s -f /usr/local/bin/python3.9 /usr/local/bin/python
   pip3 install --user six numpy
   ```

1. Install [Bazelisk](https://github.com/bazelbuild/bazelisk#installation) and [NuGet](https://docs.microsoft.com/en-us/nuget/install-nuget-client-tools#nugetexe-cli)

   ```sh
   brew install bazelisk
   brew install nuget
   ```

1. (For iOS) Install Xcode using App Store

   After that, install the Command Line Tools, too.

   ```sh
   xcode-select --install
   ```

1. (For iOS) Open [`mediapipe_api/objc/BUILD`](https://github.com/homuler/MediaPipeUnityPlugin/blob/master/mediapipe_api/objc/BUILD#L29) and modify `bundle_id`.

1. (For Android) [Install Android SDK and Android NDK](#android-configuration)

1. Run [build command](#build-command)

### M1 Mac


### Intel Mac
1. Install [Homebrew](https://brew.sh)

1. Install OpenCV 3.

   It's essentially an optional step, but if you'd like to build libraries for iOS, it's necessary because of a bug.

   ```sh
   brew install opencv@3
   brew uninstall --ignore-dependencies glog
   ```

1. Install Python and numpy

   If your Python version is **not 3.9.x**, install it here in your favorite way.

   ```sh
   brew install python

   python3.9 --version
   # Python 3.9.x
   pip3 install --user six numpy
   ```

1. Install [Bazelisk](https://github.com/bazelbuild/bazelisk#installation)

   ```sh
   brew install bazelisk
   ```

1. Install [NuGet](https://docs.microsoft.com/en-us/nuget/install-nuget-client-tools#nugetexe-cli)

   ```sh
   /usr/sbin/softwareupdate --install-rosetta

   # Install Homebrew using Rosetta 2
   # Before running the command, please check https://brew.sh/ for the correct URL
   arch -x86_64 /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

   # Install NuGet using Rosetta 2
   arch -x86_64 /usr/local/homebrew/bin/brew install nuget
   ```

1. (For iOS) Install Xcode using App Store

   After that, install the Command Line Tools, too.

   ```sh
   xcode-select --install
   ```

1. (For iOS) Open [`mediapipe_api/objc/BUILD`](https://github.com/homuler/MediaPipeUnityPlugin/blob/master/mediapipe_api/objc/BUILD#L29) and modify `bundle_id`.

1. (For Android) [Install Android SDK and Android NDK](#android-configuration)

1. Run [build command](#build-command)


# Android Configuration

1. Install [Android Studio](https://developer.android.com/studio/install)

1. Install Android SDK and NDK

   Open **SDK Manager > SDK Tools** and install Android SDK Build Tools and NDK. \
   Note the following 2 points.
      - Bazel will use the newest version of Build Tools found automatically, but the latest Bazel (4.2.1) does not support Build Tools >= 31.0.0, so you need to uncheck these versions.
      - Bazel does not support NDK >= r22 yet

   ![Android Studio (SDK Tools)](https://user-images.githubusercontent.com/4690128/144735652-21339ab0-5a45-4277-b7ee-39d106b5e1e6.png)

1. Install JDK (>= 8)

   You can [install JDK](https://developer.android.com/studio/intro/studio-config#jdk) with Android Studio.

1. Set environment variables

   - Linux/macOS
      ```sh
      # Set JAVA_HOME. Don't include extra directories
      #   GOOD: $HOME/.jdks/openjdk-17.0.1/
      #   BAD:  $HOME/.jdks/openjdk-17.0.1/bin
      export JAVA_HOME=/path/to/JDK

      # Set ANDROID_HOME
      # This directory should contain directories such as `platforms` and `platform-tools`.
      export ANDROID_HOME=/path/to/SDK

      # Set ANDROID_NDK_HOME
      # This is usually like `$ANDROID_HOME/ndk/21.4.7075529
      export ANDROID_NDK_HOME=/path/to/NDK
      ```
   - Windows

      Set them using GUI

1. Set API Level

   To support older Android, you need to specify API level for NDK in `WORKSPACE` file.\
   Otherwise, some symbols in `libmediapipe_jni.so` cannot be resolved and `DllNotFoundException` will be thrown at runtime.

   ```bzl
   android_ndk_repository(
     name = "androidndk",
     api_level = 21, # add this line
   )
   ```

# Build Command

# Known Issues

## macOS

# FAQ

## Is there any negative impact on performance by using Docker?

Docker is only used to build native libraries, not at runtime, so there is no impact on performance.\
It is possible that the build time will increase (especially when the host OS is Windows), but unless you are building libraries repeatedly, it should be much less stressful than installing all the dependent tools manually.

# Troubleshooting
