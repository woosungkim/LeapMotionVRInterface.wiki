###User Value Setting

To user, we provide many option of ShortCut component.<br>
This option will work for the type option in the UI or item or an event handler.<br>
I think to the first time user, it is difficult level setting. So, we provide setting option function in the Inspector.
To setting option properly, please check this page.

___

ShortCut component is composed of 3 setting functions.(ShortCutSetting, ItemSetting, ItemTypeSetting)

##### 1. ShortCut Setting

Role of ShortCutSetting object is setting ShortCut UI options.<br>
![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/ShortCutSetting1.PNG)
<br><br>
![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/ShortCutSetting2.PNG)
<br>

|Name | Description |
|:------------- |:------------- |
|**ShortCut Name**|Name of ShortCut object.|
|**X Position**|X Axis-Position of ShortCut in the scene.(Related Position with Main Camera)|
|**Y Position**|Y Axis-Position of ShortCut in the scene.(Related Position with Main Camera)|
|**ShortCut Type**|Enum value of ShortCut UI Type.|
|**Inner Radius**|If ShortCut UI type is Arc, Set circle radius value.|
|**Thickness**|If ShortCut UI type is Arc, Set line thickness.|
|**Each Item Degree**|Value of each item's degree in the circle.|
|**Direction**|If ShortCut UI type is stick, Set layout direction.|
|**Each Item Width**|If ShortCut UI type is stick, set width of each item.|
|**Each Item Height**|If ShortCut UI type is stick, set height of each item.|  

<br>
___

##### 2. Item Setting

Role of Item Setting is setting UI option of item.<br>
![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/ShortCutSetting3.PNG)
<br>

|Name | Description |
|:------------- |:------------- |
|**Text Font**|Set font of item name text.|
|**Text Color**|Set text color of item name text.|
|**Text Size**|Set text size of item name text.|
|**Cancel Item Label**|Set text of cancel button.|
|**Background Color**|Set background color of shortcut.|
|**Focusing Color**|Set color of focusing item.|
|**Selecting Color**|Set color of item select state.|
|**Select Speed**|Set speed item select speed. |
|**Focus Start**|Relative distance which TipPointer can accept items.<br> The higher the value, the smaller the distance.|
 
<br>
___

##### 3. ShortCut Item Setting

Role of ShortCut Item Setting is setting item's type.<br>

![](https://raw.githubusercontent.com/woosungkim/LeapMotionVRInterface/master/Images/ShortCutSetting4.PNG)
<br>

|Name | Description |
|:------------- |:------------- |
|**Item Type**|Set a Item Type.<br>Parent is a item which have another item layer.<br>Normal Button is a button item.|