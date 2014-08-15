<a href="http://tinypic.com?ref=25tj8k0" target="_blank"><img src="http://i57.tinypic.com/25tj8k0.png" border="0" alt="Image and video hosting by TinyPic"></a>

You can add a Radio Button Group from toolbox by drag-drop action. In order to add an item/items you can use addItem method like:
    
    addItem("radio", "en", ["caption English"]);
    addItem("radio", "tr", ["caption Turkish"]);
    addItem("radio", "fr", ["caption French"]);
  
  
In order to select the item, the following code snippet may be used:  
  
    getComponent("radio").value = "tr";  
  
