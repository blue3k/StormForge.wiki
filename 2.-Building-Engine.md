# Prerequisites

1. Linux sub system for windows - Tested with Ubuntu 20.04 LTS.
2. Visual Studio 2019
3. Perl for openssl build
4. CMake 3.16 or later

# Initial setup
Run Setup.cmd or Setup.sh
Setup script will download required SDK and addition libraries.

# Building Tools
Open StormForgeTools.sln and hit build for tools. Release build will place binaries to proper location so that other script can find it.

# Building Data

There are couple of types of data build depends on the step of the build process.
 1. Pre-Engine build: buildPreEngineData.cmd, This will build data for engine source code generation such as Network protocol and Result code
 1. Post-Engine build: Not implemented yet

# Building 3rdParties
After setup, 3rdParties folder have a couple of scripts for each platforms. 
* Windows: WinGen.cmd, WinBuild.cmd
* Linux LinuxGen.sh, LinuxBuild.sh
* Android: AndroidGen.cmd, AndroidBuild.cmd (not tested yet)


# For Windows build
* Visual Studio 2019
* CMakeWindowsGen.cmd: generate windows visual studio project.
* CMakeWindowsBuild.cmd: run build.


# For Linux build
* CMakeLinuxGen.cmd: generate Linux make file.
* CMakeLinuxBuild.cmd: run build.

# For Android
* NDK 15 or later, ANDROID_NDK_ROOT environment should be specified to NDK path
* Android studio with Android SDK API 23(ver 6.0 marshmellow)
* CMakeAndroidGen.cmd: generate android make file.
* CMakeAndroidBuild.cmd: run build.


# For IOS build
* coming soon
* I think you can build from cmake but might need some fixes.



