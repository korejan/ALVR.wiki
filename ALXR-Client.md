# About & Status
alxr-client is a cross-platform OpenXR based ALVR client, currently this client does not support video decoding or audio streams but this will be looked into soon, the current supported functionality is:
* Sending HMD, Controller, and hand poses.
* Full support for VR Controller inputs (buttons,Joystick,Trackpad,etc)
* Haptic feedback.
* Finger tracking support via `EXT_hand_tracking` extension.
* Connection management with server.
* Sending/Receiving some system properties, e.g:
    * Tracking space changes
    * Refresh rate changes (Quest only)
    * Client Fov/IPD

The intended use of this version of the client is to allow users with 2 or more headsets to be able to re-use them for the cases of:
* Second headset as full body tracking kit
* Be able to use different controllers with their main headset.

A guide on how to setup this up can be found [here](https://youtu.be/Y4JZaKQdmtw), although this video was originally meant for doing this specifcally with the Quest 1/2, the exact same steps apply to any supporting headset with this client. 

*Please note OpenVR Space calibrator is not supported on Linux, therefore there is no method to do space calibration on this platform*

# Tested OpenXR Runtimes
* Windows Mixed Reality
* Oculus PC and Mobile
* SteamVR (OpenXR) - Linux and Windows
* Monado
    * Linux and Windows
    * Android untested, awaiting release of android loader

# Usage

## Non Android Platforms (Linux, Windows, etc)
1. Set an active OpenXR runtime for the headset you wish the client to use. If you do not know how to do this you can use the tool [OpenXR explorer](https://github.com/maluoi/openxr-explorer).
2. Start the ALVR server/SteamVR
3. Run alxr-client(.exe), some of the available flags:
   *  `-g`, `--graphics`    Options: `D3D11/D3D12/Vulkan/Vulkan2/OpenGL/GLES/auto` default is `auto` when not specificed.
   * `--localhost`          When running the client and server on the same PC (check below).
   *  `-v`, `--verbose`     Enables verbose output to the command line.
4. The first time the client runs, a new connection should be made to the server, click on the `trust` button.
5. To exit the client, hold the controller menu button for 4 seconds.

## Android (Quest 1/2)
* Install alxr-client(-unsigned).apk via sidequest or adb
* Available System properties (set before running client)
    * `adb shell debug.alxr.graphicsPlugin OpenGL/Vulkan/Vulkan2`
    * `adb shell setprop debug.alxr.verbose true/false`

## Client & Server on the same PC.
To run the client on the same machine as the server, use the `--localhost` flag.

If you plan to use the "Tracking Only Ref" option with two headsets on the same PC (single GPU), this will only work under these conditions:
* SteamVR's OpenXR runtime must **not** be the active runtime (headset such as Vive (Pro), Valve Index only have OpenXR runtimes via SteamVR).
* The first, main headset must run an OpenVR app

# Build From Soure
## Prerequisites
### All Platforms
* Install [rustup](https://rustup.rs/)
* Install [LLVM](https://releases.llvm.org/download.html)
### Windows
Intall Visual Studio 2019 (or above), make sure the VS packages for the C++ compiler, cmake and Ninja are selected.
### Linux/Other
* Clang(-C++)
* CMake
* Ninja (preferred, cmake generator is overridable)
### Android/Quest
* Install Latest version of [Android Studio](https://developer.android.com/studio),
* Open the SDK Manager and install:
  * SDK Platforms ->  Android 11 (**API level 30**)
  * SDK Tools -> **NDK v22**, latest **CMAKE** (SDK manager version, not offical versions)
* Set the environment variables `ANDROID_SDK_HOME`, `ANDROID_NDK_HOME`, `ANDROID_NDK_ROOT`
* Install rust components:
    * `rustup target add aarch64-linux-android (+additional-android-targets)`
    * `cargo install cargo-apk`

## Deploy Builds for Non-Android Platforms (Linux/Win/etc)
1. `CD` to root of ALVR folder
2. `cargo xtask build-alxr-client (--release) (--reproducible) (--fetch)`
3. Check the folder `build/alxr_client_`*platform*

## Deploy Builds for Android (Quest 1/2)
1. `CD` to root of ALVR folder
2. `cargo xtask build-alxr-android (--release) (--reproducible) (--fetch)`
3. Check the folder `build/alxr_client_android`
4. Install via Sidequest or ADB

## Dev Builds for Non-Android Platforms (Linux/Win/etc)
1. `CD` to the root of ALVR folder
2. `cargo build -p alxr-client (--release)`
3. and/or `cargo run -p alxr-client (-- run-flags)`

## Dev Builds for Android (Quest 1/2)
1. `CD` to root of ALVR folder
2. `cargo apk build -p alxr-android-client (--release)`
3. and/or `cargo apk run -p alxr-android-client (--release)`