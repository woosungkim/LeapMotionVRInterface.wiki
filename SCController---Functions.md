#Fuctions

* **SCController()**

  This is constructor of SCController class.
  When you create this object, this object allocates SCItem object automatically.

  ```public SCController scc = new SCController();```


* **void addItem(int itemId, int groupId, String path)**

  This function add the new SCItem object into SCController object.
  This function uses SCItem class internally.
  SCItem objects have itemId, groupId and prefab name which is used by user.

  **Note : Prefab must be located in Resource directory.**
  
   ```
   public SCController scc = new SCController();
   scc.addItem(0,0,"Button");
   ```
   

* **void createView(int mode, bool IsLeftSide, bool IsVertical)**

  This function create SCView object into SCController object.
  This function calls the constructor SCView class internally.
  
  **Argument**  

  int mode : This argument decide operating mode of ShortCut

             '0' means tracking camera mode

             '1' means wrist mode

             '2' means custom position mode

  bool IsLeftSide : This argument means which side does use for wrist mode.

  bool IsVertical : This argument means Using Vertical bar mode. Default is horizontal bar mode.

  ```
  public SCController scc = new SCController();
  scc.createView(1, true, true); // This mode is wrist, leftside, vertical bar.
  ```
  
* **void setViewItem()**

  This function allocate SCItem object into SCView object because SCView object needs SCItem object to display items.
  
  ```
  public SCCController scc = new SCController();
  scc.setViewItem();
  ```

* **void setItemSize(float itemSize)**

  This function set up item Size. 

  ```
  public SCController scc = new SCController();
  scc.setItemSize(2f);
  ```

* **void setPosition(float x, float y)**
  
  If you wanna use custom position mode(mode 2), you should set up value of position(Vector3).
  Vector3 has 3-demension values(x,y,z). Actually We don't need z value. So, you should set up 2 values(x, y);
  This mode is similar to mode 0(tracking camera).
  
  ```
  public SCController scc = new SCController();
  scc.setPosition(float x, float y);
  ```

* **void onDraw(HandController controller, GameObject camera)**
  
  Unity scene operate update every frame. So, every item's position should be decided every frame.
  Role of this function is set up position of items with operating mode.
  
**Note : You must set up HandController object and Camera Object in your GameScene. If you wanna know set up those objects, check Getting Start section.**