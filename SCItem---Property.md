#Property

* **private int itemId**
 
  This value represents each item's id.
 
* **public static int maxItemNum**

  SCItem object in SCView, SCController is type of array. So you must define maxmun number of object creation.
  Default value is 200. 

* **public static int itemNum**

  This value represents current number of SCItem object.
  When you call SCController::addItem() function, this value increase automatically.

* **private int groupId**

  //update later...

* **private String itemName**

  This value represents user item name.
  Initially, this value set "item"+itemNum. But if you wanna change this value, you could change this value.

* **private String gameObjectName**

  This value represents using prefab object name.
  To use our framework in Unity, this value is essential.

  **Note : The prefab of this name must be located in Resouce directory of Asset.**