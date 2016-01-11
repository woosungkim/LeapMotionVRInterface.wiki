#Functions

* **SCItem()**
 
 Constructs an invalid SCItem object.
 For getting valid object, you should set up several options.
 
 ``` 
 public SCItem(int itemid, int groupId, String gameObjectName);
 ```
 
 So, you need item id, group id and prefab Name.

 ```
 public SCItem sci = new SCItem(0, 0, "Button"); // Add the SCItem object(id : 0, group id : 0, prefab : Button)
 ```

* **String getItemName()**

 Getter of item Name value.
 ```
 public SCItem sci = new SCItem();
 String itemName = sci.getItemName();
 ```

* **void setItemName(String itemName)**

 Setter of item Name value.
 ```
 public SCItem sci = new SCItem();
 sci.setItemName("My Item");
 ```

* **String getGameObjectName()**
 
 Getter of GameObjectName value.
 ```
 public SCItem sci = new SCItem();
 String gameObjectName = sci.getGameObjectName();
 ```

* **void setGameObjectName(String gameObjectName)**
 
 Setter of gameObjectName value.
 ```
 public SCItem sci = new SCItem();
 sci.setGameObjectName("Button");
 ```

* **int getItemId()**
 
 Getter of game item id value.
 ```
 public SCItem sci = new SCItem();
 int id = sci.getItemId();
 ```

* **void setItemId(int id)**
 
 Setter of game item id value.
 ```
 public SCItem sci = new SCItem();
 sci.setItemId(1); // set item id to '1'.
 ```

* **int getGroupId()**
 
 Getter of game item group id value.
 ```
 public SCItem sci = new SCItem();
 int groupId = sci.getGroupId();
 ```

* **void setGroupId(int groupId)**
 
 Setter of game item group id value.
 ```
 public SCItem sci = new SCItem();
 sci.setGroupId(0);// set group id to '0'.
 ```

 