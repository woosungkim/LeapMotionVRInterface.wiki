#Class SCView

This class has functions, properties about shortcut game scene.
SCView object is controlled by SCController object. Once object is created, set up scItem object data.
After setting several data relative design, show the item every frame through onDraw() method. 
We have three display mode. 

1. Tracking Camera Mode.
   - Always user items track the Camera position.

2. Wrist Position Mode.
   - User items is located in wrist position.

3. User Custom Position Mode.
   - You can set up the position anywhere in the scene.