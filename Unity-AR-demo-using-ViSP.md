## 1. Using ViSP Unity wrapper in Unity engine

This project contains in `unityProject` folder 2 demos that illustrate ViSP Unity wrapper usage. From here we suppose that you followed the previous tutorial that shows how to build `ViSPUnity` plugin.
* Start Unity engine and Download the unityProject from the [repository](https://github.com/lagadic/visp_unity) and open it in Unity engine.
* The generated dll (ViSPUnity.dll) should be pasted in the Assets folder.
* AprilTag can be downloaded from [here](https://april.eecs.umich.edu/software/apriltag/).
* You should have a similar Unity window opened, as shown below:

<p align="center">
<img src="https://github.com/redgene/visp_unity/blob/master/wiki/Unity/UnityOpening.PNG" width="400" align="center">
</p>

There are 2 projects:
- AprilTag based Augmented Reality
- Model-based Tracking

### AprilTag based Augmented Reality
For the first project, go to the folder Scenes and open "scene_ar".
* You should have a similar Unity window opened, as shown below:

<p align="center">
<img src="https://github.com/redgene/visp_unity/blob/master/wiki/Unity/scene_ar.PNG" width="400" align="center">
</p>

* Click on the 'Plane' GameObject in hierarchy and put in the values for your camera resolution in the inspector window:

<p align="center">
<img src="https://github.com/redgene/visp_unity/blob/master/wiki/Unity/InspectorWindow_scene_ar.PNG" width="200" align="center">
</p>

* Notice that the gameObject 'Cube' is a child of gameObject 'Cube_pivot'. This is done to make sure that the cube rotates about the centre of one of the faces.

* The current implementation takes care of position, scaling and rotation of cube. A small YouTube Video demonstration is also available [here](https://youtu.be/birCXp_yS6k).


### Model-based Tracking:
For the second project, go to the folder Scenes and open "scene_mbt".
* You should have a similar Unity window opened, as shown below:

<p align="center">
<img src="https://github.com/redgene/visp_unity/blob/master/wiki/Unity/scene_mbt.PNG" width="400" align="center">
</p>

For this project demonstration, we are using a 12.5cm x 12.5cm x 12.5cm cube made from cardboard. An AprilTag (8cm x 8cm) is pasted on one of its faces for initialisation of tracker. Here is a photo for reference:

<p align="center">
<img src="https://github.com/MarcPouliquenInria/visp_unity/blob/master/examples/mbtTrackerExamples/cube12x12AprilTag/cube.jpg" width="400" align="center">
</p>

* First, click on the 'Plane' GameObject in hierarchy and put in the values for your camera resolution, select the tracker type and select edges visibility in the inspector window:

<p align="center">
<img src="https://github.com/redgene/visp_unity/blob/master/wiki/Unity/InspectorWindow_scene_mbt.PNG" width="200" align="center">
</p>

* Now, click play button to start. A small YouTube Video demonstration is also available [here](https://www.youtube.com/watch?v=uBRZQMREi-E).