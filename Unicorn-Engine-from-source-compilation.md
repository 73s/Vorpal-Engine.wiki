## Windows
1. Download and install latest Vulkan SDK for Windows [here](https://vulkan.lunarg.com/sdk/home#windows)
2. Download and install Vulkan validation layers from [here](https://github.com/KhronosGroup/Vulkan-LoaderAndValidationLayers), follow Windows Build instructions [how to install them](https://github.com/KhronosGroup/Vulkan-LoaderAndValidationLayers/blob/master/BUILD.md)
3. Download repository from github ``` git clone git@github.com:Godlike/Unicorn.git && cd Unicorn ```  
4. Initialize submodules ``` git submodule init ```
5. Update submodules ``` git submodule update ```
6. Open with CMake GUI generate Visual Studio solution / Or open by Visual Studio 2017 folder with CMakeLists.txt generate cache
7. Compile it

## Linux
Ubuntu:  
```sudo apt-get install cmake git xorg-dev libglu1-mesa-dev libglm-dev graphviz libxcb-dri3-0 libxcb-present0 libpciaccess0 libpng-dev libxcb-dri3-dev libx11-dev libmirclient-dev libwayland-dev libxrandr-dev  ```
  
1. Download and install latest Vulkan SDK for Linux [here](https://vulkan.lunarg.com/sdk/home)
2. Make sure to set up environmental variables `VULKAN_SDK` and `VK_LAYER_PATH`
3. Download repository from github ``` git clone git@github.com:Godlike/Unicorn.git && cd Unicorn ```  
4. Initialize submodules ``` git submodule init ```
5. Update submodules ``` git submodule update ```
6. Create and go to your build directory ``` mkdir .build && cd .build```
7. Create a solution ``` cmake ..```
8. Compile the project ``` make -j${nproc}```
