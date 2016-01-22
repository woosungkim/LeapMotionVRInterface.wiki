###Component Setting

[Read the get started before dive >]()

To use this component, you should add several prefabs in your game scene.<br>
This component is a GUI-related processes constitute the primary.
In theory, a type of item may be added without limitation. We provide two items basically.<br>
Many sub objects are needed to make one ShortCut object.
So even if you want to skip this process, please use the pre-made prefab that in the example folder.<br>

___

##### 1. Copy files related TipPointer component from our repository.

TipPointer and ShortCut are sort of GUI component. So, these components has many factors other than simple scripts. Those factors are contained in our repository, please copy all the user asset.
<br>
![](https://github.com/woosungkim/LeapMotionVRInterface/blob/master/Images/TipPointer2.PNG)
<br>
___
##### 2. Make new empty game object, add the script 'ShortCutController'.

We made this component using MVC pattern. So once you add this script in your ShortCut object, you can use component normally.
<br>
![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/ShortCut1.PNG)
<br>

___

##### 3. Make three sub game objects in ShortCut Object. And then add each script.

These sub game objects are ShortCutSetting, ItemSetting, Item Hierarchy.<br>

![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/ShortCut2.PNG)
<br>

After create objects, please drag these objects to ShorCutController object's option.<br>
![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/ShortCut12.PNG)
<br><br>
This is sub objects below.<br>
![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/ShortCut3.PNG)
<br><br>
![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/ShortCut4.PNG)
<br><br>
![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/ShortCut5.PNG)
<br><br>

___


##### 4. In the Item Hierarchy object, please add the Layer object.

Because of multiple item level layer, you need layer concept object.<br>
And then add the script 'ShortCutItemLayer' into the layer object. After attach this script, input the name of item object.<br>
![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/ShortCut6.PNG)
<br>

___

##### 5. Add items in the layer which you want to use in your ShortCut object.

In the layer object, you can add the item objects. These items need script 'ShortCutItem' to setting item configuration.
So please attach this script to item objects. After attach this script, input the name of item object.<br>
![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/ShortCut7.PNG)
<br>

___

##### 6. Add the action event handler object and script into item objects.

For the event handling, you should add object of event Handler. Please create object, attach to item object.<br>
![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/ShortCut9.PNG)
<br>
![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/ShortCut8.PNG)

**Important!!**
Action event script must import class 'EventScript'. And then you must override virtual method.<br>
This method is handler method.

![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/ShortCut11.PNG)




 