## Software requirements:
* Before building solution for application, your computer should have ViSP and some other third party libraries (like OpenCV) installed that may be used in the project. Detailed download and installation tutorials are available on the [ViSP main page](http://visp-doc.inria.fr/doxygen/visp-daily/). _ViSP 3.1.0_ was used for this project.
* Visual Studio (2015 Community Edition used in our case) should be installed for building the solution and creating dynamic linked library (DLL). 
* Unity Engine (2017.4.1 used in our case)

## Using CMake to generate solution File:
Here, we explain how to generate DLLs for your Unity project using the code available [here](https://github.com/lagadic/visp_unity/tree/master/vispWrapper). You will notice .cpp, .h and CMakeLists.txt are present in the folder.

* Open CMake and fill in the paths for source code and build folder. An example image is shown below:

<p align="center">
<img src="https://github.com/lagadic/visp_unity/blob/master/wiki/Usage/1_CMake-1.PNG" width="400" align="center">
</p>

* Press "Configure" button, and select your compiler/generator. In our case we will use Visual Studio 14 2015 Win64. Press "Finish" button and configuration will start.

<p align="center">
<img src="https://github.com/lagadic/visp_unity/blob/master/wiki/Usage/2_CMake-2_SpecifyGenerator.PNG" width="400" align="center">
</p>

* After this, you may have to edit the path (VISP_DIR), as shown below. Click "Configure" to remove red lines and "Generate" to generate solution file.

<p align="center">
<img src="https://github.com/lagadic/visp_unity/blob/master/wiki/Usage/3_CMake-3_Configure.PNG" width="400" align="center">
</p>

<p align="center">
<img src="https://github.com/lagadic/visp_unity/blob/master/wiki/Usage/4_CMake-4_Configure_2.PNG" width="400" align="center">
</p>

<p align="center">
<img src="https://github.com/lagadic/visp_unity/blob/master/wiki/Usage/5_CMake-5_Generate.PNG" width="400" align="center">
</p>

* You will notice the solution present in the 'build' folder:

<p align="center">
<img src="https://github.com/lagadic/visp_unity/blob/master/wiki/Usage/6_SolutionFile.PNG" width="400" align="center">
</p>

## Using Visual Studio to generate DLL:
* Open the project in VS by opening the .sln file generated in the build folder.
* Switch to Release from Debug (default)
* Build the solution by clicking on "Build Solution" in Build menu. There might be some errors: for example header files not found. In that case, you need to explicitly include the directories that contain the required header files. For example: [Check this image](https://github.com/lagadic/visp_unity/blob/master/wiki/Usage/Error.PNG).

<p align="center">
<img src="https://github.com/lagadic/visp_unity/blob/master/wiki/Usage/7_DLLGenerated.PNG" width="400" align="center">
</p>

* Building solution should now generate the required dll file (as shown below) that is to be pasted in the 'Assets' folder in the Unity Project.

<p align="center">
<img src="https://github.com/lagadic/visp_unity/blob/master/wiki/Usage/8_DLLPresent.PNG" width="400" align="center">
</p>


## Unity Demo
After this, you may run the project in Unity. Some important steps are given in the next document: [Running Project in Unity Engine](https://github.com/lagadic/visp_unity/wiki/Running-in-Unity)