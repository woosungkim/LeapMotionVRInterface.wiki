####Gesture Handler

**Define your own gesture handler.**

For diving gesture event handler from each game object in Unity scene, we made handler in to the Gesture Factory.<br>
This script must implement one of Gesture classes. Once handler class import a Gesture class, gesture recognition will be operated automatically.<br>

Let's see the example code.<br><br>

___

#####public override void DoAction()

This method is defined in each gesture classes(Cirlcle, Swipe, Keytab, Screentab, Grabbing, FlipHand, User).
For using gesture event, you must override this method. If you override this method, event handler is operated automatically when gesture is captured.<br>

```
public class SwipeGestureEx : Swipe_Gesture {

    public override void DoAction()
    {
        GameObject obj = GameObject.Find("Cube");
        obj.GetComponent<Renderer>().material.color = Color.red;
       
    }
}
```

This is example code of gesture event handler.<br>
This class import Swipe_Gesture and override DoAction() method. <br>
Logic of event handler is in DoAction method. if gesture is captured, event handler logic is operated.  
