#Property

* **public GameObject trackedCamera**

  - This object is needed because of game mode 0(tracking game camera).
  - This value is initialized by onDraw() method.

* **public HandController handcontroller**

  - This object is needed because of game mode 1(tracking wrist).
  - This value is initialized by onDraw() method.

* **public bool IsLeftSide**

  - This value decide which side do you want to attach short cut.
  - This value is setted up by SCController object.

* **public SCItem[] scItem**

  - SCItem objects are used to user item display.
  - Objects are setted up by SCController object.

* **private float itemSize**

  - This value is used to set up item size.
  - Objects are setted up by SCController object.

* **private Hand hand**

  - This object is used to get wrist position value and leap hand model.
  - This value comes from Leap Motion Device every frame.

* **private Frame frame**

  - This object is very important because of getting frame data.
  - This object comes from Leap::Controller object.

* **Vector3 _initPos**

  - This value is used to decide initial position of user items.
  - This value is setted up Vector3.zero always.

* **Vector3 userPos**

  - This value is used to mode 3(user custom position)
  - This value is initialized by SCController::setPosition(float x, float y).

  ```
  public SCController scc = new SCController();
  scc.setPosition(2,2); // set custom position to (2.0,2.0,0)
  ```

* **public Controller controller**

  - This object is needed to getting frame object.

* **private Arm arm**

  - This object is needed to getting arm position data.
  - This object comes from Hand object.
 
  ```
  public Arm arm = Hand.Arm;
  ```

* **private int mode**

  - This value decides GameObject mode.

* **private bool IsVertical**

  - This value decides item align type.
  - true is vertical type, false is horizontal type.