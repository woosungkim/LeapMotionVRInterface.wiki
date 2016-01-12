####Swipe_Gesture

[사진 올리기]

**Define custom gesture logic.**

Leap Motion provides swipe gesture with basic option. Actually, it is not possible to determine the exact gesture value because of sensor error.<br>
It is a class that correct this swipe gesture of accuracy.<br>

___
<br>
**Memebers**

|Name | Description |
|:------------- |:------------- |
|[**Vector _direction**]()||
|[**Vector _startPoint**]()||
|[**Vector _endPoint**]()||
|[**Vector _min**]()||
|[**Vector _max**]()||
|[**SwipeGesture _swipe_gesture**]()||
|[**int _useDirection**]()||
|[**char _useAxis**]()||
<br>
___
<br>
**Methods**

|Name | Description |
|:------------- |:------------- |
|[**float GetProgress()**]()|Get progress of gesture in latest frame.|
|[**int IsClockWise()**]()|Get hand side of gesture.|
|[**bool SetGestureCondition(int direction, float minProgress)**]()|Set user gesture condition.|
|[**bool SetMaxRadius(float radius)**]()|Set maximum value of circle radius.|
|[**bool SetMaxProgress(float times)**]()|Set maximum value of circle Progress.|
|[**bool SetMaxArc(float arc)**]()|Set maximun value of circle arc.|