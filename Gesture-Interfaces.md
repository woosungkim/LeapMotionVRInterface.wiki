####Gesture Interfaces

**Interface Class for Gesture recognition**

This classes are interface class. If you want to make your own gesture pattern, should implement this class.<br>

___

##### 1. IGesture.

This interface class is parent class for all gesture classes.<br>
All gesture classes must import this interfaces.

**Members**

|Name | Description |
|:------------- |:------------- |
|[**Controller _leap_controller**]()|This value is need to tracking hand datas.|
|[**Frame lastFrame**]()|This value is need to getting latest frame.|
|[**bool isChecked**]()|This is flag for checking whether gesture has occurred.|
|[**bool isRight**]()|If isRight is flag which hand was checked in frame. |
|[**UseArea _useArea**]()|User setting for gesture recongnition.|
|[**UsingHand _usingHand**]()|User setting which user want to use.|
|[**MountType _mountType**]()|Value of state of mountType.|
|[**GestureType _gestureType**]()|This value indicates this object's gesture type.|
|[**HandList Hands**]()|Recognized hand list.|

___

**Methods**

|Name | Description |
|:------------- |:------------- |
|[**void CheckGesture()**]()|This method checks whether gesture has occurred.|
|[**void UnCheck()**]()|After handler method is invoked, should be called this method for setting isChecked flag.|
|[**IsEnableGestureHand**]()|Get hand side of gesture.|
|[**DoAction**]()|Virtual script about gesture event handler|