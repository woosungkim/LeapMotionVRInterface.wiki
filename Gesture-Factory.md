####Gesture Factory

![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/GestureMovie.gif)

**Create and manage your Leap Motion gesture!.**

[Read the get started before dive >](https://github.com/woosungkim/LeapMotionVRInterface/wiki/Getting-Started)

**Overview**<br>

Gesture Factory is one of parts of our project, providing several interface with leap motion standard library about gesture.
In the Unity system, all of game object must have Update routine. If you don't have other object about gesture process, Update routine of game object have logic about gesture process. In other words, All game object is depended on gesture. 
That is not good application task flow. 

Basically, components has 4-gesture class(circle, swipe, keytab, screentab : Leap Motion basic gesture), those classes implement IGesture interface class.
These interface class has essential members. So, If you want to make your own gesture in our components, you should implement IGesture class.

Also, we provides handler virtual function. This funcion is called in gesture recognition routine, So if you want to make gesture event handler function, just override this function.

Most of the gesture processing related methods , is a virtual function . Accordingly , if required to you and can be re- applied at a low level .

In addition, it will provide the UserGesture class template for users who want to use the other gesture logic.
Users may be to use this class is to override the two methods in UserGesture class.(GestureCondition(), DoAction())

___

**Class Hierarchy**<br>

![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/Gesture%20classes.PNG)<br>
All of our Gesture classes and user gesture class imported IGesture interface.
IGesture interface has several essential members and methods. <br>
Classes that inherits IGesture is largely divided into two.<br>
1.Leap Motion Gesture.<br>
2.User Custom Gesture.<br><br>
In order to use the gesture provided by the Leap Motion, use one of the 4 classes given.<br>
Or, to use the gesture of your own, you can use the UserGesture class.<br>

**Do not forget that the two cases both create a handler class.** <br>
Find out more details at the [component setting](https://github.com/woosungkim/LeapMotionVRInterface/wiki/Gesture-Factory-Component-Setting) section.
