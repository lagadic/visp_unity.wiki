## Software requirements:
* Before building solution for application, your computer should have ViSP and some other third party libraries (like OpenCV) that may be used in the project installed. Detailed download and installation tutorials are available on the [ViSP main page](http://visp-doc.inria.fr/doxygen/visp-daily/). _ViSP 3.1.0_ was used for this project.
* Visual Studio (2015 Community Edition used in our case) installed for building the solution and creating dynamic linked library (DLL). 
* Unity Engine (2017.4.1 used in our case)


## Using CMake to generate solution File:
Here, we explain how to generate DLLs for your Unity project using the code available on [GitHub](https://github.com/lagadic/visp_unity/tree/master/vispWrapper). You will notice .cpp, .h and CMakeLists.txt are present in the folder. For detailed explanation, refer here.

* Open CMake and fill in the paths for source code and build folder. An example image is shown below
**image1** 
* Press "Configure" button, and select your compiler. In our case we will use Visual Studio 11 Win64. Press "Finish" button and configuration will start.
* After this, you may have to edit the path, as shown below. Click "Configure" to remove red lines and "Generate" to generate solution file.


## Using Visual Studio to generate DLL:
* Open the project in VS by open the .sln file generated in the build folder.
* Build the solution by clicking on "Build Solution" in Build menu. There might be some errors: for example header files not found. In that case, you need to explicitly include the directories that contain the required header files.
* Building solution should now generate the required dll file that is to be pasted in the 'Assets' folder in the Unity Project.


