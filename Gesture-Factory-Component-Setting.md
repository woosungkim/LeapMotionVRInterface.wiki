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

![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/GestureFactorySetting.PNG)<br>
When you add the related files in asset, you are recommended that you store only the files related to gesture separately.
<br>
___

##### 2. Create empty Game Object in your game scene, attach cutsom handler class script.

If you make a name associated the gameobject's name with gesture it will be helpful. The gameobject will serve to recognize and process a gesture.
<br>
![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/GestureSetting1.PNG)<br>
<br>

___

##### 3. In you script editor(example, Visual Studio or mono develop), import a Gesture class what you want to use.

<br>
![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/GestureSetting2.PNG)
<br>
**Note : Because each gesture class is inherited 'MonoBehaviour' , on this issue, please do not worry.**<br>
___

##### 4. In the Unity Inspector, you should modify gesture options.

When you import a gesture class, you can use option in Inspector.
<br>
![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/GestureSetting3.PNG)


___

##### 5. For handle the gesture event, please override method 'DoAction()'.

![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/GestureSetting4.PNG)
<br>
Let me explain this code below.
```
    public override void DoAction()
    {
        GameObject obj = GameObject.Find("Find"); // Find game object to adjust action.
        obj.GetComponent<Renderer>().material.color = Color.red; // Change color of cube object.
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

![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/GestureFactorySetting.PNG)<br>
When you add the related files in asset, you are recommended that you store only the files related to gesture separately.
<br>

___

##### 2. Create empty Game Object in your game scene, attach cutsom handler class script.

If you make a name associated the gameobject's name with gesture it will be helpful.
The gameobject will serve to recognize and process a gesture.

![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/UserGesture%20step1.PNG)
<br>

___

##### 3. In you script editor(example, Visual Studio or mono develop), import a UserGesture.

**Note : Because UserGesture is inherited 'MonoBehaviour' , on this issue, please do not worry.**<br>

![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/UserGesture%20step2.PNG)
<br>

___

##### 4. You should override two methods 'GestureCondition()' and 'DoAction()'.

**WORRY : This step is very important! Please read carefully and hoping.**<br>
GestureCondition() method is responsible for checking the operating conditions for the user-defined gesture.<br>
It always has a routine for operating this method internally within the Update(). If you override only this method,
gesture checking is operated normally.<br>

The return type of GestureCondition() method is 'bool'. Therefore, I hope the results returned for gesture recognition.
<br>
![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/UserGesture%20step6.PNG)<br>
1)GestureCondition()<br>
![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/UserGesture%20step3.PNG)<br>
<br>
2)DoAction()<br>
![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/UserGesture%20step4.PNG)
<br>
**Note : If you want to make handler method outside of DoAction(), please make method and call inside 'DoAction()'**<br><br>
3)Handler method<br>
![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/UserGesture%20step5.PNG)
<br>