####ScreenTab_Gesture

![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/GestureFactoryEXScreenTab.gif.gif)

Leap Motion provides Screen Tab gesture with basic option. Actually, it is not possible to determine the exact gesture value because of sensor error.<br>

However, in this case , there is no special improvements. The gesture is because they have a Key tab gesture many similarities to belong to a part of the swipe gesture.<br>
If we provide any improvement, it is determined that the rather may be subject to disadvantages, depending on the user.

So, if you want to modify gesture condition, please override method 'CheckGesture()'.

___

**User Options**<br>

![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/GestureClassesEx04.PNG)
<br><br>

|Name | Description |
|:------------- |:------------- |
|**Mount Type**|User setting for Leap Motion device mount type.|
|**Using Hand**|The hand that you want to capture.|
|**Use Area**|The area that you want to capture.|
<br>

___
**Class Members**

|Name | Description |
|:------------- |:------------- |
|**ScreenTapGesture _screentap_gesture**|ScreenTapGesture object for getting current gesture value.|
|**Vector _direction**|The direction of finger tip motion.|
|**Vector _position**|The position where the gesture is registered.|
|**float _maxForwardVelocity**|The maximum speed of finger tip.|
|**float _maxDistance**|The maximum distance of this valid gesture.|
<br>

___
<br>
**Class Methods**

|Name | Description |
|:------------- |:------------- |
|**void DoAction()**|Virtual script about gesture event handler|
|**Vector GetDirection()**|Get progress of gesture in latest frame.|
|**Vector GetPosition()**|Get position of detected gesture.|
|**bool SetMaxVelocity(float velocity)**|Set maximum value of key tab speed.|
|**bool SetMaxDistance(float distance)**|Set maximum value of gesture maintance distance.|

