###Component Setting

[Read the get started before dive >](https://github.com/woosungkim/LeapMotionVRInterface/wiki/Getting-Started)

All you need to know in order to use this component are three element.
These things must necessarily be included in the internal game scene because these things are the minimum elements to use this component.<br>

We provide a completed Game Scene. This game scene's name is CT_Example. If you open this scene, you can show Camera Transition component.<br>
If you want to customize with this component, you can take game objects in scene.<br>

For understanding this component, please check sub game object in the game scene below.<br>

![](https://raw.githubusercontent.com/flashwade03/Images/master/Images/CameraTransition0.PNG)
<br>
<br>
___

####1. LM_HMDCamera

![](https://raw.githubusercontent.com/flashwade03/Images/master/Images/CameraTransition1.PNG)
<br><br>

This is main camera module. This is essential element for Camera Transition.<br>
This camera object is kind of Card Board camera.<br>

___

####2. Switcher

![](https://raw.githubusercontent.com/flashwade03/Images/master/Images/CameraTransition2-1.PNG)
<br>
HDCamera mode inspector.
<br><br>
![](https://raw.githubusercontent.com/flashwade03/Images/master/Images/CameraTransition2-2.PNG)
<br>
Infrared Camera mode inspector.
<br><br>

Role of this game object is only change camera view between AR and VR mode.<br>
This object have another object of camera device.<br>
Before start to use this game scene, please set option 'Target' to Main Camera.<br>

___

####3.Gesture

```
public class CameraTransitionHandlerVRInf : GrabbingHand_Gesture {

    SwitcherInfraredCamera switcher;

    public override void DoAction()
    {
        switcher = SwitcherInfraredCamera.GetInstance();
        switcher.switchCameraToVR();
    }
}
```
This is infrared Camera mode's event handler script.
<br><br>

```
public class CameraTransitionHandlerAR : GrabbingHand_Gesture {

    SwitcherHDCamera switcher;

    public override void DoAction()
    {
        switcher = SwitcherHDCamera.GetInstance();
        switcher.switchCameraToAR();
    }
}
```
This is HDCamera mode's event handler script.
<br><br>

This is a gesture event handler method. For handling switcher class, you should get Switcher class's instance.
We make Switcher class using singleton pattern. So, if you call Switcher::GetInstance(), you can get instance.

In this class, you can call two method.<br>

|Name | Description |
|:------------- |:------------- |
|**Switcher getInstance()**|Call the Swithcer instance(singleton pattern).|
|**void switchCameraToVR()**|This function converts the VR in AR.|
|**void switchCameraToAR()**|This function converts the AR in VR.|