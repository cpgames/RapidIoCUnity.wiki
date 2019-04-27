Below is a simple tutorial on getting started with RapidMVC. It is based off of BasicExample in the Unity project. It will help you learn the basics of RapidMVC dependency injection, signal mapping, modelView, and scene setup.

1. Let's create a new project and import RapidMVCUnity.unitypackage.

2. Create new scene, let's call it RapidTutorialScene.

3. Because RapidMVC is ideally suited for multi-scene setups, I prefer to organize everything in folders labeled by their individual scene names, like so:
![Folder structure](https://github.com/cpgames/RapidMVCUnity/blob/master/doc/FolderStructure.png)

If you've noticed I've also created some extra folders:
* view - scripts deriving from ComponentView.
* model - non-monobehavior scripts used to pass data between views or signals.
* signal - all scene-related signals.
* resources - all scene-specific resources (e.g. prefabs).
You are however welcome to organize folders however you like, but I found that this structure works best for me.

4. Open "view" folder we've just created, and create a new script "RapidTutorialSceneView", this will be our main (and only) scene in this tutorial.

5. Open RapidTutorialSceneView in your IDE, and modify your scene view to derive from cpGames.core.RapidMVC.MainSceneView, you can remove auto-generated Start and Update functions. It should look something like this: 
```
using cpGames.core.RapidMVC; 
public class RapidTutorialSceneView : MainSceneView 
{ 
}
```
6. Next lets create our view and model. In the same "view" folder, create new script. Call it "SphereView". In the "model" folder create script SphereModel. Open SphereModel first. It should not derive from anything, and will simply contain our data. In this tutorial it will hold sphere's color and size. Your SphereModel should look something like this:
```
using UnityEngine;
public class SphereModel
{
    public Color sphereColor = Color.white;
    public float sphereSize = 1.0f;
}
```
7. Now open SphereView. This will be our ComponentModelView. It will accept SphereModel as a generic argument. When the model is updated, it will update the sphere's color and size:
```
using cpGames.core.RapidMVC;
using UnityEngine;
public class SphereView : ComponentModelView<SphereModel>
{
    protected override void UpdateModel()
    {
        GetComponent<Renderer>().material.SetColor("_Color", Model.sphereColor);
        transform.localScale = Vector3.one * Model.sphereSize;
    }
}
```
8. But how will we assign the model to the view? There are several options. In this tutorial I will cover injecting a signal, and mapping it to a function that will update our model. Go back to Unity, in the "signal" folder create a new script "UpdateSphereSignal" and open it in IDE.  

9. This will be our signal that notifies any listeners that new SphereModel is being issued. Derive it from a generic Signal with a SphereModel parameter:
```
using cpGames.core.RapidMVC;
public class UpdateSphereSignal : Signal<SphereModel> { }
```
10. Now we've created a signal, but to be able to inject it into SphereView, we must first bind it to context. Open again your RapidTutorialSceneView. This is a good place to bind your data as soon as the scene loads. For convenience, SceneView already provides an overridable function for that called MapBindings - this is where we will bind the signal with the local context:
```
using cpGames.core.RapidMVC;
public class RapidTutorialSceneView : MainSceneView
{
    protected override void MapBindings()
    {
        base.MapBindings();
        Rapid.Bind<UpdateSphereSignal>(ContextName);
    }
}
```
Notice the required `base.MapBindings();` call, it's only required for the MainSceneView as it binds important signals itself.
When we pass UpdateSphereSignal as a generic argument, Rapid will call an empty constructor and create a new instance of UpdateSphereSignal under the hood. Also specifying ContextName parameter, makes binding local. If we were to call it parameterless: `Rapid.Bind<UpdateSphereSignal>();`, UpdateSphereSignal will be bound to Root context. For more information on Contexts, see documentation [here](https://github.com/cpgames/RapidMVC/wiki/Contexts-and-Bindings).  

11. Now that our signal is binded, lets create an injected property in SphereView:
```
using cpGames.core.RapidMVC;
using UnityEngine;
public class SphereView : ComponentModelView<SphereModel>
{
    [Inject]
    public UpdateSphereSignal UpdateSphereSignal { get; set; }

    protected override void UpdateModel()
    {
        GetComponent<Renderer>().material.SetColor("_Color", Model.sphereColor);
        transform.localScale = Vector3.one * Model.sphereSize;
    }
}
```
This lets Rapid know, that as soon UpdateSphereSignal is binded, it will be injected in all views with UpdateSphereSignal property.
Notice that our `[Inject]` attribute is parameterless (it can also take keyData as a parameter to identify specific binding by a unique key, you can read more on keys [here](https://github.com/cpgames/RapidMVC/wiki/Keys-and-KeyFactories)). In this case empty keyData, means binding will be identified by its value type, i.e. UpdateSphereSignal type.  

12. Now that our signal is injected, we still need to actually update the model. For that we will use [injected signal mapping](https://github.com/cpgames/RapidMVC/wiki/Injected-Signal-Mapping). Add OnUpdateSphere method that will update the SphereView's model with that from our signal:
```
using cpGames.core.RapidMVC;
using UnityEngine;
public class SphereView : ComponentModelView<SphereModel>
{
    [Inject]
    public UpdateSphereSignal UpdateSphereSignal { get; set; }

    public void OnUpdateSphere(SphereModel model)
    {
        Model = model;
    }

    protected override void UpdateModel()
    {
        GetComponent<Renderer>().material.SetColor("_Color", Model.sphereColor);
        transform.localScale = Vector3.one * Model.sphereSize;
    }
}
```
`OnUpdateSphere` will be called automatically every time UpdateSphereSignal is dispatched. As mentioned earlier, details on injected signal mapping can be found [here](https://github.com/cpgames/RapidMVC/wiki/Injected-Signal-Mapping).  

13. Finally we need to create a controller that will update our model. In the same "view" folder create SphereControllerView script. It should also inject UpdateSphereSignal, but this time it will dispatch it. We will tween sphereSize and sphereColor between two values in a loop:
```
using System.Collections;
using cpGames.core.RapidMVC;
using UnityEngine;
public class SphereControllerView : ComponentView
{
    private readonly SphereModel _model = new SphereModel();
    private float _timeIntoAnimation = 0f;

    public float updateInterval = 3.0f;
    public float animationDuration = 30.0f;
    public Color colorStart = Color.white;
    public Color colorEnd = Color.red;
    public float sizeStart = 1.0f;
    public float sizeEnd = 10.0f;

    [Inject]
    public UpdateSphereSignal UpdateSphereSignal { get; set; }

    private void Start()
    {
        StartCoroutine(UpdateSphereModel());
    }

    private IEnumerator UpdateSphereModel()
    {
        _model.sphereColor = Color.Lerp(colorStart, colorEnd, _timeIntoAnimation / animationDuration);
        _model.sphereSize = Mathf.Lerp(sizeStart, sizeEnd, _timeIntoAnimation / animationDuration);
        UpdateSphereSignal.Dispatch(_model);
        yield return new WaitForSeconds(updateInterval);
        _timeIntoAnimation = (_timeIntoAnimation + updateInterval) % animationDuration;
    }
}
```