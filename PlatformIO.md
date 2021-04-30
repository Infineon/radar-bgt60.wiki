# PlatformIO

## Introduction

If you are new to PlatformIO, download and install Visual Studio Code first and then the PlatformIO plugin. Please follow the instructions on the [official website](https://docs.platformio.org/en/latest/integration/ide/pioide.html). Then go through [this tutorial](https://diyprojects.io/install-ide-platformio-extension-visual-studio-code-vscode-windows-32-bit-linux/#.XOVQP44zYnI) to get started with PlatformIO in VSCode and create a new project.

## Library Installation

With the project created, now the library and its dependencies can be configured in the **Platform.ini Project File**. This file, located in the project root folder, includes one(or several) building environments *[env:__]*.

In the environment section, the platform, board, and framework are specified. PlatformIO will take care of downloading and installing the dependencies.

In the following example, we use the the *XMC1100 Evaluation Kit*:
```
[evn:xmc1100_boot_kit] //TODO:Check if this the right Platform
platform = infineonxmc
board = xmc1100_boot_kit
framework = arduino

lib_deps=
# Using a library name
60ghz-radar //TODO:Change to final name

#Using the repository URL
    https://github.com/Infineon/60ghz-radar.git#master //TODO:Change to final URL
```
<!-- You can also simply take the platform.ini file from the main *BGT60* repo. This file includes all settings for using this library with different platforms: -->