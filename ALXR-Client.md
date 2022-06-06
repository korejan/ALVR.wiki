# About & Status
ALXR is a cross-platform/device OpenXR based client for ALVR. This project is still a work in progress, audio & microphone support is currently android (all flavours) only.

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
* Hololens 2 (physical-arm64 & Emulator-x64)
* Leap Motion Controller (Ultraleap's OpenXR API Layer for `EXT_hand_tracking` extension)
* Asus Rog 2 Phone
* Samsung Galaxy S10/S20/S22
* Xiaomi Mi 10T Pro

# Usage
## All Versions

Download the [ALVR server](https://github.com/alvr-org/ALVR/releases/tag/v18.2.1) (v18.2.1 as of writing), follow the steps to install, setup and run on any of the supported platforms. 

Please disable the `Foveated encoding` option in the ALVR dashboard before use, this is currently not supported and will cause the views to be incorrectly rendered.

Controllers/Hands may have positions and/or orientations mis-aligned, this is due to the server and controller emulation profiles originally being tuned for oculus controllers, the server will be updated to better suit various OpenXR controllers in the near future. Until then you can either zero out all of the position and rotation offsets in the dashboard advance controller settings or set them to a particular value to better match alignment. Please note:
* Each controller emulation profile will require different position/rotation offsets (if not only zero'ing them out).
* If you change the controller emulation profile afterwards these offsets will be reset and you will need to set them again.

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

## UWP (x64/arm64) / Hololens 2 (Device / Emulator)
1. For Hololens 2/WMR users, make sure WMR OpenXR runtime is up to date, you can obtain the latest version from the Microsoft Store.
2. Install the uwp app bundle (*alxr-client-uwp_x.x.x.x_x64_arm64(_debug).msixbundle*)
    * Prior to this you may need to install the app certifcate `alxr_client_TemporaryKey.pfx` (obtained from the release page).
3. For windows desktop users, set an active OpenXR runtime for the headset you wish the client to use. If you do not know how to do this you can use the tool [OpenXR explorer](https://github.com/maluoi/openxr-explorer).
4. For Hololens 2 **Emulator users only**:
    * Server client discover may not work in which case you can manually add an entry to the trusted client list with the emulator adaptor address (note this address always changes between sesions).
    * You will need to forward ports in the VM for the server to establish a connection:
![emulator_port_fordwarding](https://user-images.githubusercontent.com/64199710/172047956-d5cb77d1-cd4d-4a9b-9758-78e708098064.png)
5. Run alxr-client-uwp from the start menu.
6. The first time the client runs, a new connection should be made to the server, click on the `trust` button.

Left closing/ed hand shape maps to grip value/click.
Right closing/ed hand shape maps to trigger value/click.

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

### UWP/Hololens 2
* Intall Visual Studio 2022, make sure the VS packages for the C++ compiler and cmake are selected.
* Install the base UWP installer packages, make sure the following are selected:
    * "C++ (v143) Universal Windows Platform tools" (for x64 targets such as Hololens2 emulator)
        * vs installer component: _Microsoft.VisualStudio.ComponentGroup.UWP.VC_
    * "C++ (v143) Universal Windows Platform tools (AMR64)"
        * vs installer component: _Microsoft.VisualStudio.Component.UWP.VC.ARM64_
    * "Windows 10 SDK (10.0.20348.0)"
* In addition to the base rust(up) install, you will need to install nightly rust builds for UWP builds, you can run the following:
    1. `rustup toolchain install nightly`
    2. `rustup component add rust-src --toolchain nightly-x86_64-pc-windows-msvc`
    3. `rustup update`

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
* You may also need to set `JAVA_HOME`, you can refer to the jre included with android studio, typically the path for this is:
    * Windows: _C:\Program Files\Android\Android Studio\jre_
    * Linux: _/opt/android-studio/jre_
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

## Deploy Builds for UWP/Hololens 2
1. `CD` to root of ALVR folder
2. `cargo xtask build-alxr-uwp(-x64* | -arm64*) (--release) (--reproducible) (--fetch)`
3. Check the folder *build/(debug/release)/alxr_client_uwp
* Without the arch suffixes all arch targets are built into a single installable app bundle (.msixbundle).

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

## Dev Builds for UWP/Hololens 2
1. In the command line run the `vcvarsall.bat` with either the following arguments:
    * For x64 builds: `"vs-path/vcvarsall.bat" x64 uwp 10.0.20348.0 -vcvars_ver=14.32.31326`
    * For arm64 builds: `"vs-path/vcvarsall.bat" amd64_arm64 uwp 10.0.20348.0 -vcvars_ver=14.32.31326`
2. If you have the standalone version of cmake installed and in the system path you may run into issues making a compitable UWP build, in this case change your system path to make visual studio's version of cmake be used.
3. `CD` to the root of ALVR folder
4. Optional: `cargo update`
5. `cargo +nightly build -Z build-std=std,panic_abort -p alxr-client-uwp --target (x64|aarch64)-uwp-windows-msvc (--release)`

## Dev Builds for Android (Any Flavour)
1. `CD` to root of ALVR folder
2. Optional: `cargo update`
3. `cargo apk build -p alxr-(android-client|client-quest|client-pico) (--release) (--target-dir=target/(quest|pico)*)`
4. and/or `cargo apk run -p alxr-(android-client|client-quest|client-pico) (--release) (--target-dir=target/(quest|pico)*)`
* If testing multiple android flavors please set `--target-dir` option as workaround to a limitation of cargo-apk, if not incorrect shared libraries for specific platform will be packaged.
