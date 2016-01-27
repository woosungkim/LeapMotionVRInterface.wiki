####KeyTab Gesture

![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/GestureFactoryEXKeyTab.gif.gif)

Leap Motion provides Key Tab gesture with basic option. Actually, it is not possible to determine the exact gesture value because of sensor error.<br>

However, in this case , there is no special improvements. The gesture is because they have a screen tab gesture many similarities to belong to a part of the swipe gesture.<br>
If we provide any improvement, it is determined that the rather may be subject to disadvantages, depending on the user.

So, if you want to modify gesture condition, please override method 'CheckGesture()'.

___

**User Options**<br>

![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/GestureClassesEx03.PNG)
<br><br>

|Name | Description |
|:------------- |:------------- |
|**Mount Type**|User setting for Leap Motion device mount type.|
|**Using Hand**|The hand that you want to capture.|
|**Use Area**|The area that you want to capture.|
<br>

___
<br>
**Class Members**

|Name | Description |
|:------------- |:------------- |
|**KeyTapGesture _keytab_gesture**|KeyTapGesture object for getting current frame value.|
|**Vector _direction**|The direction of finger tip motion from gesture.|
|**Vector _position**|The position where the key tap is registered.|
|**float _maxDownVelocity**|The maximum speed of finger tip.|
|**float _maxDistance**|The maximum value of valid gesture.|
<br>
___
<br>
**Class Methods**

|Name | Description |
|:------------- |:------------- |
|**void DoAction()**|Virtual script about gesture event handler|
|**Vector GetDirection()**|Get progress of gesture in latest frame.|
|**Vector GetPosition()**|Get position of detected gesture.|
|**bool SetMaxDownVelocity(float velocity)**|Set maximum value of key tab speed.|
|**bool SetMaxDistance(float distance)**|Set maximum value of gesture maintance distance.|

