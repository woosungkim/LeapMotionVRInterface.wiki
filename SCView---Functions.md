#Functions

* **SCView(SCItem[] scItem, bool IsLeftSide, int mode, bool IsVertical)**
  
  Constructs an valid SCView object.
  SCItem object is array data type. And you need several data for setting display mode.
  scItem is array of SCItem object, IsLeftSide is which arm do you want to use Shortcut mode 2. Mode is shorcut mode number.
  And IsVertical is value of align type.

  If you wanna use this function, call the method SCController::createView(int mode, bool IsLeftSide, bool IsVertical).

  ```
  public SCController scc = new SCController();
  scc.createView(mode, IsLeftSide, IsVertical);
  ```

* **float getItemSize()**

  Getter of item size value.
  To use this function, call the method SCController::getItemSize();

  ```
  public SCController scc = new SCController();
  float itemSize = scc.getItemSize(2f); // set size 2.0
  ```

* **void setItemSize(float itemSize)**
  
  Setter of item size value.
  To use this function, call the method SCController::setItemSize(float itemSize);

  ```
  public SCController scc = new SCController();
  scc.setItemSize(2f);
  ```

* **float getItemSize()**
  
  Getter of item size value.
  To use this function, call the method SCController::getItemSize();

  ```
  public SCController scc = new SCController();
  float itemSize = scc.getItemSize();
  ```

* **void setPosition(float x, float y)**
  
  Setter of item position.
  If you wanna call this function, call the method SCController::setPosition(float x, float y).
  When you call this function, object creates Vector3 type value internally(x,y,z).

  ```
  public SCController scc = new SCController();
  scc.setPosition(2,2) //  set up the position Vector3(2.0, 2.0, 0).
  ```

* **Vector3 getPosition()**
  
  Getter of item position.
  if you wanna call this function, call the method SCController::getPosition().
  ```
  public SCController scc = new SCController();
  Vector3 position = scc.getPosition();
  ```

* **AllocatieItem()**

  Very, Very, Very, important method.
  You have SCItem object already but that is not game object. So you need to connect between SCItem object and GameObject what you want. Role of this function is connect between SCItem and GameObject internally.
  To use this function, call the method SCController::setViewItem();
  ```
  public SCController scc = new SCController();
  scc.setViewItem();
  ```

* **void onDraw(HandController handcontroller, GameObject trakedCamera)**

  This function represents drawing function every frame with mode value.
  When user call the method 'SCController::onDraw(HandController handcontroller, GameObject trakedCamera), SCController object call this method internally.

  ```
  public SCController scc = new SCController();
  scc.onDraw(handcontroller, trackedCamera);
  ```
  
  