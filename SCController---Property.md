#Property

* **private SCView scv**
  
  Role of SCController object is control SCItem and SCView object. So SCController object needs those objects.
  For Example, you call the function 'onDraw' of SCController object, object calls that function of SCView object      internally.
  This value is initialized by function 'createView()'.

* **private SCItem[] sci**

  Actually SCItem object is multiple objects. 
  So this type of value should be array.
  This values are initialized by function 'addItem()'.

  ```
  public void addItem(int itemId, int groupId, String path)
  {
	if(SCItem.itemNum < SCItem.maxItemNum)
        {
             sci[SCItem.itemNum] = new SCItem(itemId, groupId, path);
            
        }else{
                Console.WriteLine("Can't add the Item!");
       }
  }
  ```

* **private SCController scController**
//Update later...