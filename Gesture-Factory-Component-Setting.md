###Component Setting

[Read the get started before dive >]()

To use this component, you should install essential scripts and create gesture gameobject.<br>
If you want to know setting progress, please follow steps below.<br><br>
### 4-Basic Gesture
<br>
Leap Motion provides 4-basic gesture(Circle, swipe, Keytab, Screentab). But those gestures have a low accuracy.<br>
Gesture Factory we offer was complemented this. It changed the conventional gesture check period to apply conditions divided smaller.<br>
We provide a number of methods that can change the condition of the gesture. So, if you want to change the condition,
please call mothods. I'll over in a later section for details of each gesture.<br>
Fist, let's understand the process you go through in order to use this component.
Please follow well through the process below.<br>

##### 1. Copy gesture classes from our repository.

![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/UserGesture%20step1.PNG)<br>
When you add the related files in asset, you are recommended that you store only the files related to gesture separately.
<br>
___

##### 2. Create empty Game Object in your game scene, attach cutsom handler class script.

If you make a name associated the gameobject's name with gesture it will be helpful. The gameobject will serve to recognize and process a gesture.
<br>
![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/Gesture%20step2.PNG)<br>
<br>

___

##### 3. In you script editor(example, Visual Studio or mono develop), import a Gesture class what you want to use.

<br>
![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/Gesture%20step3.PNG)
<br>
**Note : Because each gesture class is inherited 'MonoBehaviour' , on this issue, please do not worry.**<br>
___

##### 4. If you want to modify gesture detection condition, call method 'SetGestureCondition()' in 'void Start()' method.

If you override this method, the conditions are set internally. So, we provide serveral override this method(different conditions). Those methods are contained all gesture classes.
 
<br>
![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/Gesture%20step4.PNG)
<br>
Let me explain this code below.
```
    void Start()
    {
        SetGestureCondition(1, 1.0f); // Set rotate direction clockwise, set gesture completion progress '1.0'
    }
```

___

##### 5. For handle the gesture event, please override method 'DoAction()'.

![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/Gesture%20step5.PNG)
<br>
Let me explain this code below.
```
    GameObject obj;

    protected override void DoAction()
    {
        obj = GameObject.Find("Cube"); // Find object with tag 'Cube'
        obj.GetComponent<Renderer>().material.color = Color.blue; // Change the color of cube to blue color.
    }
```
___
<br>

### UserGesture

This class provides the developer to the desired logic of its own.<br>
Let's make an example of changing the color of the cube after recognizing gesture to understand this section.
Please according to the following procedure.
<br>
##### 1. Copy gesture classes from our repository.

![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/UserGesture%20step1.PNG)<br>
When you add the related files in asset, you are recommended that you store only the files related to gesture separately.
<br>

___

##### 2. Create empty Game Object in your game scene, attach cutsom handler class script.

If you make a name associated the gameobject's name with gesture it will be helpful.
The gameobject will serve to recognize and process a gesture.

![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/UserGesture%20step2.PNG)
<br>

___

##### 3. In you script editor(example, Visual Studio or mono develop), import a UserGesture.

**Note : Because UserGesture is inherited 'MonoBehaviour' , on this issue, please do not worry.**<br>

![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/UserGesture%20step3.PNG)
<br>

___

##### 4. You should override two methods 'GestureCondition()' and 'DoAction()'.

**WORRY : This step is very important! Please read carefully and hoping.**<br>
GestureCondition() method is responsible for checking the operating conditions for the user-defined gesture.<br>
It always has a routine for operating this method internally within the Update(). If you override only this method,
gesture checking is operated normally.<br>

The return type of GestureCondition() method is 'bool'. Therefore, I hope the results returned for gesture recognition.<br>![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/UserGesture%20step4.PNG)<br>
1)GestureCondition()<br>
```
    protected override bool GestureCondition()
    {
        bool result = false;// Result of gesture recognition.

        foreach (Hand hand in Hands) // All of hands captured.
        {
            if (IsUpward) // This is true, if you look at palm of the above directions.
            {
                result = true;
                break;
            }

            if (IsGrab) // This is true, if you have a grabbing hand pose.
            {
                result = true;
                break;
            }
        }

        return result; //return result of gesture recognition.
    }
```
<br>
2)DoAction()<br>
```
    protected override void DoAction()
    {
        //base.DoAction();
        if (IsUpward)
        {
            ChangeColor(Color.blue);//Handler method to change cube blue color.
        }

        if (IsGrab)
        {
            ChangeColor(Color.red);//Handler method to change cube red color.
        }

    }
```
**Note : If you want to make handler method outside of DoAction(), please make method and call inside 'DoAction()'**<br><br>
3)Handler method<br>
```
    public void ChangeColor(Color color)
    {
        obj = GameObject.Find("Cube");//Find the gameobject of handle.
        obj.GetComponent<Renderer>().material.color = color;//Change the color of cube.

    }
```
<br>

