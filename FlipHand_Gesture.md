###FlipHand_Gesture

![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/GestureFactoryEXFlipHand.gif.gif)

**Use easy hand gesture!**

Leap Motion API has a factor about position between fingers and palm. Using this factor, you can calculate one value.
This value means direction vector of palm. We think that this factor can be used define new gesture. So, we provide this gesture type.<br> This gesture has a very high reliability compared to other LeapMotion gesture.<br>

___

**User Options**<br>

![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/GestureClassesEx06.PNG)
<br><br>

|Name | Description |
|:------------- |:------------- |
|**Mount Type**|User setting for Leap Motion device mount type.|
|**Using Hand**|The hand that you want to capture.|
|**Use Area**|The area that you want to capture.|
<br>

______
<br>
**Class Members**

|Name | Description |
|:------------- |:------------- |
|**PalmDirection PalmDirection**|Which side does user want to use.|
|**MountType MountType**|Value of state of mountType.|
|**UseArea UseArea**|User setting for gesture recongnition.|
|**UsingHand UsingHand**|User setting which user want to use.|
|**GestureType _gestureType**|This value indicates this object's gesture type.|
<br>

___
<br>
**Class Methods**

|Name | Description |
|:------------- |:------------- |
|**void DoAction()**|Virtual script about gesture event handler|
|**bool IsEnableGestureHand()**|Get hand side of gesture.|
|**bool SetGestureCondition()**|Set user gesture condition.|
|**bool IsCorrectHandDirection(Hand hand)**|If palm direction is same with user condition, this method return true.|
