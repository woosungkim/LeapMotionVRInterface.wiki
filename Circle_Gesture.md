####Circle_Gesture

![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/GestureFactoryEXCircle.gif)

**Define custom gesture logic.**

Leap Motion provides circle gesture with basic option. Actually, it is not possible to determine the exact gesture value because of sensor error.<br>
It is a class that correct this circle gesture of accuracy.<br>

___
<br>
**Members**

|Name | Description |
|:------------- |:------------- |
|[**float _maxRadius**]()|The value that maximun value of checked circle radius.|
|[**float _maxArc**]()|The value that maximun value of checked circle arc.|
|[**int _isClockwise**]()|The value whether circle direction is clockwise. '1'is clockwise, '-1'is counter clockwise.|
|[**float _progress**]()|The value of gesture progress of gesture circle in latest frame.|
|[**float _startProgress**]()|If gesture state is Gesture.GestureState.STATE_START, this value is stored.|
|[**float _endProgress**]()|If gesture state is Gesture.GestureState.STATE_STOP, this value is stored.|
<br>
___
<br>
**Methods**

|Name | Description |
|:------------- |:------------- |
|[**void DoAction()**]()|Virtual script about gesture event handler|
|[**float GetProgress()**]()|Get progress of gesture in latest frame.|
|[**int IsClockWise()**]()|Get hand side of gesture.|
|[**bool SetGestureCondition(int direction, float minProgress)**]()|Set user gesture condition.|
|[**bool SetMaxRadius(float radius)**]()|Set maximum value of circle radius.|
|[**bool SetMaxProgress(float times)**]()|Set maximum value of circle Progress.|
|[**bool SetMaxArc(float arc)**]()|Set maximun value of circle arc.|