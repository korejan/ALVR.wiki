## Usage

### Non Android Platforms (Linux, Windows, etc)
1. Set an active OpenXR runtime for the headset you wish the client to use. If you do not know how to do this you can use the tool [OpenXR explorer](https://github.com/maluoi/openxr-explorer).
2. Start the ALVR server/SteamVR
3. Run alxr-client(.exe), some of the available options:
   *  -g, --graphics    Choices: `D3D11/D3D12/Vulkan/Vulkan2/OpenGL/GLES/auto` default is `auto` when not specificed.
   * --localhost        When running the client and server on the same PC (check below).
   *  -v, --verbose     Enables verbose output in the commandline.
4. New connection should be made to the server, click on the `trust` button
5. To exit the client, hold the controller menu button for 4 seconds.

### Android (Quest)
1. Install alxr-client.apk via sidequest or adb
2. Override options `TODO`

### Client & Server on the same PC.
If you plan to use the alxr-client in conjunction the ALVR server option "*Tracking Reference Only*" with 2 headsets, the main (non-ALVR) headset must run an OpenVR

## Build From Soure
### Prerequistes
#### All Platforms
* Install [rustup](https://rustup.rs/)
* Install [LLVM](https://releases.llvm.org/download.html)
#### Windows
Intall Visual Studio 2019 (and above), make sure the VS packages for the C++ compiler, cmake and Ninja are selected.
#### Linux/Other
* Clang(-C++)
* CMake
* Ninja (preferred, is overriable)
#### Android/Quest
* Install Latest version of [Android Studio](https://developer.android.com/studio),
* Open the SDK Manager and install:
  * SDK Platforms ->  Android 11 (**API level 30**)
  * SDK Tools -> **NDK v22**, latest **CMAKE** (SDK manager version, not offical versions)
* Set the environment variables `ANDROID_SDK_HOME`, `ANDROID_NDK_HOME`, `ANDROID_NDK_ROOT`
* Install rust components:
    * `rustup target add aarch64-linux-android (`*+additional-android-targets*`)`
    * `cargo install cargo-apk`

### Dev Builds for Non-Android Platforms (Linux/Win/etc)
1. `CD` to the root of ALVR folder
2. `cargo build -p alxr-client (--release)`
3. `cargo run -p alxr-client (--` *run-flags*`)`

### Dev Builds for Android(Quest)
1. `CD` to root of ALVR folder
2. `cargo apk build -p alxr-android-client (--release)`
3. `cargo apk run -p alxr-android-client (--release)`

### Deploy Builds for Non-Android Platforms (Linux/Win/etc)
1. `CD` to root of ALVR folder
2. `cargo xtask build-alxr-client (--release) (`*additional-flags*`)`
3. Check the folder `build/alxr_client_`*platform*

### Deploy Builds for Android(Quest)
1. `CD` to root of ALVR folder
2. `cargo xtask build-alxr-android (--release) (`*additional-flags*`)`
3. Check the folder `build/alxr_client_android`
4. Install via Sidequest or ADB

