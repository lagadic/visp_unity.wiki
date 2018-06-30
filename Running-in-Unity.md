## Testing the project in Unity

* Download the unityProject from the [repository](https://github.com/lagadic/visp_unity) and open it in Unity engine.

* The generated dll (ViSPUnity.dll) should be pasted in the Assets folder.

* You should have a similar Unity window opened, as shown below:

<p align="center">
<img src="https://github.com/lagadic/visp_unity/blob/master/wiki/Unity/UnityOpening.JPG" width="400" align="center">
</p>

* Click on the 'Plane' GameObject in hierarchy and put in the values for your camera resolution in the inspector window, as shown below:

<p align="center">
<img src="https://github.com/lagadic/visp_unity/blob/master/wiki/Unity/CameraResolution.png" width="200" align="center">
</p>

* AprilTag can be downloaded from [here](https://april.eecs.umich.edu/software/apriltag/).

* Notice that the gameObject 'Cube' is a child of gameObject 'Cube_pivot'. This is done to make sure that the cube rotates about the centre of one of the faces.

* The current implementation takes care of position, scaling and rotation of cube. A small YouTube Video demonstration is also available [here](https://youtu.be/birCXp_yS6k).