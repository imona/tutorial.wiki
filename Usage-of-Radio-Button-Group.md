## Transient Radio Button

You can add a Radio Button Group from toolbox by drag-drop action. In order to add an item/items you can use addItem method like:
```javascript
addItem("radio", "en", ["caption English"]);
addItem("radio", "tr", ["caption Turkish"]);
addItem("radio", "fr", ["caption French"]);
```
  
In order to select the item, the following code snippet may be used:  
```javascript
getComponent("radio").value = "tr";
```
## Persistent Radio Button

Persistent Radio Button is a rendering type of Lists. 
```javascript
getComponent("radio").selectByKey = "tr";  
```
