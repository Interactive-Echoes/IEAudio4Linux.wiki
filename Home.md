<div align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="https://github.com/Interactive-Echoes/IECore/raw/master/Resources/IE-Brand-Kit/IE-Logo-Alt-NoBg.png">
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/Interactive-Echoes/IECore/raw/master/Resources/IE-Brand-Kit/IE-Logo-NoBg.png">
  <img alt="IELogo" width="128">
  </picture>
</div>

# Welcome to the IEAudio4Linux Wiki!

**IEAudio4Linux** is a lightweight, modern C++ wrapper for ALSA, simplifying Linux audio development.

***

## Prerequisites

### Compiling IEAudio4Linux

IEAudio4Linux requires the ALSA (Advanced Linux Sound Architecture) Library Development package to be installed.

#### RHEL Based (Fedora)

On Red Hat and derivatives like Fedora:

```sh
sudo dnf install alsa-lib-devel
```

#### Debian Based (Ubuntu)

On Debian and derivatives like Ubuntu:

```sh
sudo apt install libasound2-dev
```

## Getting Started

Launch your preferred terminal and navigate to a empty working directory.  
Clone IEAudio4Linux to the working directory. 
```bat   
git clone https://github.com/Interactive-Echoes/IEAudio4Linux.git
cd IEAudio4Linux
```
IEAudio4Linux uses CMake as its build system. To get started, ensure you have CMake installed and follow these steps:

1. **Generate Build Files:**  
    ```bat
    cmake -S . -B ./build
    ```
    This command creates a `./build` directory where all the CMake-generated files will be placed.

2. **Build IEAudio4Linux:**  
    ```bat
    cmake --build ./build
    ```
    After building, you can find the library in the `./build/bin` directory named `IEAudio4Linux`.

## Integrating IEAudio4Linux

To integrate the built IEAudio4Linux library into your application:

1. **Include IEAudio4Linux in Your Project:**  
    Add the IEAudio4Linux directory to your application's project directory or if your application is using Git simply call:
    ```bat
    git submodule add https://github.com/Interactive-Echoes/IEAudio4Linux.git ThirdParty/IEAudio4Linux
    git submodule init .
    ```

2. **Update `CMakeLists.txt`:**  
    In your application's `CMakeLists.txt`, include IEAudio4Linux by adding:
    ```cmake
    add_subdirectory(<path_to_IEAudio4Linux>)
    # Example: add_subdirectory(ThirdParty/IEAudio4Linux)
    target_link_libraries(<your-target> PUBLIC IEAudio4Linux)
    ```
    Alternatively, you can link against the DLL using other methods if preferred.

3. **Build IEAudio4Linux:**  
    Make sure `IEAudio4Linux` library is in the expected directory

***
