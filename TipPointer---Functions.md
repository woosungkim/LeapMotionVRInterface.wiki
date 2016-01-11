#Functions

* **createValue(void)**

  Leap::Finger object has enum value of finger. For example, Leap::Finger.FingerType.TYPE_THUMB represents thumb finger.
  So, TipPointer class alocate this value in own property::type.
  Type of type[] is array. This value has 5 elements.

  ```
  type[0] = Finger.FingerType.TYPE_THUMB;
  type[1] = Finger.FingerType.TYPE_INDEX;
  type[2] = Finger.FingerType.TYPE_MIDDLE;
  type[3] = Finger.FingerType.TYPE.RING;
  type[4] = Finger.FingerType.TYPE.PINKY;
  ```

* **void createPointer(void)**

  TipPointer is able to set several shape. To change shape of TipPointer, you must set prefab in inspector of TipPointer script.

  And user object in game scene should be dynamic allocation. For the dynamic allocation of game object, you should use this function. 
  Once you call this function, TipPointer object is created internally.
  
  ```
  TipPointer tip_pointer = new TipPointer();
  tip_pointer.createPointer();
  ```

* **setPointer(void)**

  Created TipPointer object is invalid object initially because to many valid object cause hardware resource problem.
  To set valid, you should call this function. 
  When you call this function, Object checked set valid state.

  ```
  TipPointer tip_pointer = new TipPointer();
  tip_pointer.setPointer();
  ```

* **Collider FindClosestPointableObject(Vector3 pointing_position)**

  For sensitive operation, we needs correction valid area.
  In the TipPointer object, this object call this function. After function call, function finds closest item which is able to choose.
  
  All of job this function is operated internally. This is not user area.

  ```
  TipPointer tip_pointer = new TipPointer();
  tip_pointer.FindClosestPointableObject(pointing_position);
  ```

* **void UpdatePointPosition(void)**

  To use TipPointer objects correctly, set position of objects every frame through function 'FixedUpdate()'.
  This function checks state of TipPointer::pointerRightPool.active and pointerLeftPool.active.
  If value is true, this function set correct position beside correct finger position automatically.
  
  ```
  TipPointer tip_pointer = new TipPointer();
  tip_pointer.UpdatePointPosition();
  ```

  