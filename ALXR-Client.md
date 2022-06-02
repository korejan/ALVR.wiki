# About & Status
ALXR is a cross-platform/device OpenXR based client for ALVR. This project is still a work in progress and currently lacks microphone & audio streaming.

# Tested OpenXR Runtimes
* Windows Mixed Reality
    * Hololens2 (Arm64, x64-emulator), Windows-x64 
* Oculus PC and Mobile
* SteamVR (OpenXR) - Linux and Windows
* Monado
    * Linux, Windows, Android

# Tested HMDs / Devices
* Quest 2 (Both Mobile & PC Oculus OpenXR runtimes)
* HTC Vive
* Valve Index
* Lenovo Explorer
* Hololens 2
* Leap Motion Controller (Ultraleap's OpenXR API Layer for `EXT_hand_tracking` extension)
* Asus Rog 2 Phone
* Samsung Galaxy S10/S20/S22
* Xiaomi Mi 10T Pro

# Usage
## All Versions

Download the [ALVR server](https://github.com/alvr-org/ALVR/releases/tag/v18.2.1) (v18.2.1 as of writing), follow the steps to install, setup and run on any of the supported platforms. 

Please disable the `Foveated encoding` option in the ALVR dashboard before use, this is currently not supported and will cause the views to be incorrectly rendered.

## Non Android Platforms (Linux, Windows, etc)
1. Set an active OpenXR runtime for the headset you wish the client to use. If you do not know how to do this you can use the tool [OpenXR explorer](https://github.com/maluoi/openxr-explorer).
2. Start the ALVR server/SteamVR
3. Run alxr-client(.exe), some of the available flags:
   *  `-g`, `--graphics`    Options: `D3D11/D3D12/Vulkan/Vulkan2/OpenGL/GLES/auto` default is `auto` when not specificed.
   *  `d`, `--decoder`      Options: `NVDEC/CUVID/D3D11VA/VAAPI/CPU` default is `D3D11VA` on windows and `VAAPI` on linux
   *  `--decoder-thread-count=N`    Only applies to CPU based decoding.
   * `--localhost`          When running the client and server on the same PC (check below).
   *  `-v`, `--verbose`     Enables verbose output to the command line.
4. The first time the client runs, a new connection should be made to the server, click on the `trust` button.
5. To exit the client, hold the controller menu button for 4 seconds.

## Android

If you are going to use Monado (for generic android), before starting please make sure that your device has the minimum required Vulkan extensions to run Monado [here](https://monado.pages.freedesktop.org/monado/vulkan-extensions.html).
To check this you can either check if your device details has already been uploaded to [vulkan.gpuinfo](https://vulkan.gpuinfo.org/) or install a tool such as [VulkanCapsViewer](https://vulkan.gpuinfo.org/download.php).

* Install alxr-client(*-platform-specific*).apk via sidequest or adb
  * The version without a *-platform-specific* postfix is the generic version.
* If installing the generic android version, the Android OpenXR runtime broker/loader: *installable_runtime_broker-release.apk* must be installed and an OpenXR runtime must be made active in the broker UI before starting the client.
* If installing the generic android version on a device without any OpenXR runtime your only option is too build/install Monado *openxr_android-(inProcess|outOfProcess)-release.apk*

## Client & Server on the same PC.
To run the client on the same device / host OS as the server, use the `--localhost` flag. Please note, currently this only works with a TCP connection.

If you plan to use the "Tracking Only Ref" option with two headsets **on the same host OS**, this will only work under these conditions:
* SteamVR's OpenXR runtime must **not** be the active runtime (headset such as Vive (Pro), Valve Index only have OpenXR runtimes via SteamVR).
* The first, main headset must run an OpenVR app

# Build From Soure
## Prerequisites
### All Platforms
* Install [rustup](https://rustup.rs/) and install rust
* Install [LLVM](https://releases.llvm.org/download.html)
* Install [Python3](https://www.python.org/downloads/)

### Windows
* Intall Visual Studio 2022, make sure the VS packages for the C++ compiler, cmake and Ninja are selected.
* Install [Vulkan SDK](https://vulkan.lunarg.com/sdk/home#windows) (make sure glslangValidator is selected)
* Optional CUDA-toolkit (for cude-interop)

### Linux/Other
* Clang(-C++)/gcc(g++)
* CMake
* Ninja (preferred, cmake generator is overridable)
* [Vulkan SDK](https://vulkan.lunarg.com/sdk/home#linux) (make sure glslangValidator is installed)
* Optional CUDA-toolkit (for cude-interop)
* ffmpeg

### Android (All Flavours)
* Install Latest version of [Android Studio](https://developer.android.com/studio),
* Open the SDK Manager and install:
  * SDK Platforms ->  Android 12 (**API level 32**)
  * SDK Tools -> **NDK v24.0.8215888**, latest **CMAKE 3.18.1 or higher** 
* Set the environment variables `ANDROID_SDK_ROOT`, `ANDROID_NDK_ROOT`
* Install rust components:
    * `rustup target add aarch64-linux-android armv7-linux-androideabi x86_64-linux-android i686-linux-android`
    * `cargo install cargo-apk --git https://github.com/korejan/android-ndk-rs.git --branch android-manifest-entries`
      * Do not install other versions, they currently do not generate some of the required Android manifest entries.

## Pre-Build
If the repository has been cloned with `git clone` only, before you begin making a build you will need to pull the ALXR-engine git-submodule:
1. `CD` to root of ALVR folder
2. run `git submodule update --init --recursive`

## Deploy Builds for Non-Android Platforms (Linux/Win/etc)
1. `CD` to root of ALVR folder
2. `cargo xtask build-alxr-client (--release) (--reproducible) (--fetch) (--bundle-ffmpeg*) (--no-nvidia**)`
   * `--bundle-ffmpeg` is linux only
   * `--no-nvidia` disables CUDA interop.
3. Check the folder *build/(debug/release)/alxr_client_(windows|linux)(_cuda)

## Deploy Builds for Android (Any Flavour)
1. `CD` to root of ALVR folder
2. `cargo xtask build-alxr-android (--release) (--reproducible) (--fetch) (--generic) (--oculus-quest) (--pico-neo) (--all-flavors)`
   * OR: `cargo xtask build-alxr-(quest|pico)`
3. Check the folder *build/(debug/release)/alxr_client_android*
4. Install via Sidequest or ADB

## Dev Builds for Non-Android Platforms (Linux/Win/etc)
1. `CD` to the root of ALVR folder
2. Optional: `cargo update`
3. `cargo build -p alxr-client (--release) (--features=cuda-interop)`
4. and/or `cargo run -p alxr-client (--release) (--features=cuda-interop) (-- *run-flags*)`

## Dev Builds for Android (Any Flavour)
1. `CD` to root of ALVR folder
2. Optional: `cargo update`
3. `cargo apk build -p alxr-(android-client|client-quest|client-pico) (--release) (--target-dir=target/(quest|pico)*)`
4. and/or `cargo apk run -p alxr-(android-client|client-quest|client-pico) (--release) (--target-dir=target/(quest|pico)*)`
* If testing multiple android flavors please set `--target-dir` option as workaround to a limitation of cargo-apk, if not incorrect shared libraries for specific platform will be packaged.
