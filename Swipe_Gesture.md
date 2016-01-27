####Swipe_Gesture

![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/GestureFactoryEXSwipe.gif.gif)

**Define custom gesture logic.**

Leap Motion provides swipe gesture with basic option. Actually, it is not possible to determine the exact gesture value because of sensor error.<br>
It is a class that correct this swipe gesture of accuracy.<br>

___

**User Options**<br>

![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/GestureClassesEx02.PNG)
<br><br>

|Name | Description |
|:------------- |:------------- |
|**Sensitivity**|It represents the sensitivity of the gesture.<br> The closer to zero it is sensitive.|
|**Mount Type**|User setting for Leap Motion device mount type.|
|**Using Hand**|The hand that you want to capture.|
|**Swipe Direction**|The direction of a desired user gesture. |
|**Use Area**|The area that you want to capture.|
<br>

___
<br>
**Class Members**

|Name | Description |
|:------------- |:------------- |
|**Vector _direction**|The value of detected gesture axis.|
|**Vector _startPoint**|The start point of detected gesture.|
|**Vector _endPoint**|The end point of detected gesture.|
|**Vector _min**|Minimum value of user configuration.|
|**Vector _max**|Maximun value of user configuration.|
|**SwipeGesture _swipe_gesture**|SwipeGesture object for getting current gesture value.|
|**int _useDirection**|User configuration that user want to check direction.|
<br>
___
<br>
**Class Methods**

|Name | Description |
|:------------- |:------------- |
|**void DoAction()**|Virtual script about gesture event handler|
|**int AnyHand()**|Get hand side of gesture.|
|**Vector GetDirection()**|Get direction of detected gesture.|
|**bool SetGestureCondition(char axis, int direction)**|Set user gesture condition.|
|**bool SetGestureCondition(char axis, float max, int direction)**|Set user gesture condition.|
|**bool SetBoundary(Vector3 boundary)**|Set gesture recognition boundary.|
|**bool SetMaxVelocity(float velocity)**|Set the maximum speed of the hand to be captured. |
|**bool SetMaxLength(float length)**|Set the maximum length of gesture.|