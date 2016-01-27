###GrabbingHand_Gesture

![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/GestureFactoryEXGrabbingHand.gif.gif)

**Use your grabbing hand.**

Leap Motion API has a factor about position between fingers and palm. Using this factor, you can calculate one value.
This value means that hand state is grabbing. We think that this factor can be used define new gesture.
So, we provide this gesture type.
This gesture has a very high reliability compared to other LeapMotion gesture.<br>

___

**User Options**<br>

![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/GestureClassesEx05.PNG)
<br><br>

|Name | Description |
|:------------- |:------------- |
|**Mount Type**|User setting for Leap Motion device mount type.|
|**Using Hand**|The hand that you want to capture.|
|**Use Area**|The area that you want to capture.|
<br>

___
<br>
**Members**

|Name | Description |
|:------------- |:------------- |
|**bool IsGrab**|If hand state change to Grabbing, this flag set on.|
|**MountType MountType**|Value of state of mountType.|
|**UseArea UseArea**|User setting for gesture recongnition.|
|**UsingHand UsingHand**|User setting which user want to use.|
|**GestureType _gestureType**|This value indicates this object's gesture type.|
<br>
___
<br>
**Methods**

|Name | Description |
|:------------- |:------------- |
|**void DoAction()**|Virtual script about gesture event handler|
|**bool IsEnableGestureHand()**|Get hand side of gesture.|
|**bool SetGestureCondition()**|Set user gesture condition.|
|**bool IsGrabbingHand(float velocity)**|If hand state is grabbing, this method return true.|
