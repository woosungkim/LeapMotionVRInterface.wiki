#Property

* **Switcher _instance**

  Because of type of class(singleton), user can get only one object of Switcher class.
  If _instance value is null, class create new instance automatically and internally.
  If you want to get class object, call the method getInstance().

  ```
  Switcher switcher = Switcher.getInstance();
  ```

* **enum CameraState**

  This property represents state of view.
  CameraState.AR is state of AR view and CemeraState.VR is state of VR view.
  It is not public member and can change using method.

* **GameObject _target**

  Switcher class must know camera position. So, this value must be allocated to camera object.

* **GameObject quadForeground**

  This object represent AR panel. switch method control position of this object.
  This is not public member and can change position using method.

* **Vector3 vrPos**

  This value is quadForeground panel position of VR mode.
  This is not public variable. switchCameraRutine() method uses this value. 

* **Vector3 arPos**

  This value is quadForeground panel position of AR mode.
  This is not public variable. switchCameraRutine() method uses this value.