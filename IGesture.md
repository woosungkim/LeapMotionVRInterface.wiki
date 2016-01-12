####IGesture

**Interface Class for Gesture recognition**

This class is interface class. If you want to make your own gesture pattern, should implement this class.<br>

___

**Members**

|Name | Description |
|:------------- |:------------- |
|[**Controller _leap_controller**]()|This value is need to tracking hand datas.|
|[**Frame lastFrame**]()|This value is need to getting latest frame.|
|[**bool isChecked**]()|This is flag for checking whether gesture has occurred.|
|[**bool isRight**]()|If isRight is flag which hand was checked in frame. |
|[**bool isPlaying**]()|If gesture state is Gesture.GestureState.STATE_START, this flag is setted.|

___

**Methods**

|Name | Description |
|:------------- |:------------- |
|[**bool SetConfig()**]()|The role of this method is setting configuration of gesture.|
|[**void CheckGesture()**]()|This method checks whether gesture has occurred.|
|[**void UnCheck()**]()|After handler method is invoked, should be called this method for setting isChecked flag.|
|[**int AnyHand()**]()|After this method is invoked , it tells us that you have captured any hand . |