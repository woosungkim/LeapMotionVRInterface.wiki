###Component Setting

[Read the get started before dive >]()

To use this component, you should add several prefabs in your game scene.<br>
If you want to know setting progress, please follow steps below.<br>
We don't use Leap Motion hand model but Leap Motion camera sensor datas because if the application of the target is moblie, made size badly load of resources to it.<br>
Instead, a Pointer of TipPointer would solve that problem.<br>
Please follow well through the process below.<br>

##### 1. Copy files related TipPointer component from our repository.

TipPointer and ShortCut are sort of GUI component. So, these components has many factors other than simple scripts.
Those factors are contained in our repository, please copy all the user asset.<br>
<br>
![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/TipPointer1.PNG)

![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/TipPointer2.PNG)
<br>
___

##### 2. Create new empty gameobject, input the 'PointerController'.

We made this component using MVC pattern. So once you add script 'PointerController' in empty object, you can use all the features normally.<br>

![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/TipPointer3.PNG)
<br>

___

##### 3. Create 'PointerSetting' game object, add in controller object.

The role of this object is to set the option of TipPointer. <br>
This object is included are attributes of the pointer itself be user.<br>

![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/TipPointer4.PNG)
<br>

___


##### 4. Drag 'PointerSetting' object and 'Main Camera' object in Controller object.

TipPointer component needs two object for option setting and position setting.
'PointerSetting' and 'Main Camera' solve them.<br>
So, drag 'PointerSetting' object and 'Main Camera' game object in Controller object.<br>

![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/TipPointer5.PNG)
<br>
