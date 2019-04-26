## About
RapidMVCUnity is an extension of RapidMVC for Unity3D. 

This document only covers Unity extension of RapidMVC. For comprehensive documentation of core RapidMVC library see [RapidMVC Documentation](https://github.com/cpgames/RapidMVC/wiki).

## Scene Setup
The most important part of getting RapidMVC to work in Unity is a correct scene setup. Each of your scenes should consist of SceneView/MainSceneView as a root gameobject and a collection of ComponentViews as its children. 

Here's an example of a correct scene setup (see BasicExample):
![Correct Scene Setup](https://github.com/cpgames/RapidMVCUnity/blob/master/doc/CorrectSceneSetup.PNG)
SceneView is a root gameobject in the scene. All gameobjects with ComponentView's (in this case Sphere) are its children. (If you are not using a ComponentView-component on a gameobject, it does not need to follow the hierarchy).

Here's an example of incorrect scene setup:
![Incorrect Scene Setup](https://github.com/cpgames/RapidMVCUnity/blob/master/doc/IncorrectSceneSetup.PNG)
Sphere is not a child of SceneView, meaning it wont be able to find the local context when trying to register the view with Rapid.