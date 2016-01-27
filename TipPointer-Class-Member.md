###Class Member

![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/ShorCutMemberEx.gif)
<br>
To control this component, maybe you need severl class members(variable, method).<br>
So, we provide public class members.<br>
Please check list below before develop you application.<br>

|Name | Description |
|:------------- |:------------- |
|**bool _IsAppearing**|This value indicates state of displaying ShorCut object.<br>If this value is true, ShortCut state is on.|
|**void Appear()**|Role of this method is turn on the ShortCut object.|
|**void Disappear()**|Role of this method is turn off the ShortCut object.|
<br><br>

**Example Source**<br>
To Explain this section, we show you a example source.<br>
This script is a gesture event handler script. If swipe gesture is captured, call the methods ShorCutController::Appear(), ShortCutController::Disappear().<br><br>

```
public class ONOFFEX : Swipe_Gesture {

    public GameObject obj;

    public override void DoAction()
    {
        if(!obj.GetComponent<ShortcutController>().IsAppearing)//If shorcut state is not appear.
        {
            obj.GetComponent<ShortcutController>().Appear();
        }
        else//If shortcut state is appear
        {
            obj.GetComponent<ShortcutController>().Disappear();
        }
    }
	
}
```