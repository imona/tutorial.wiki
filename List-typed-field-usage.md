You can add a List to a form by right clicking and selecting "Add List". In order to select a List Item by its key, you can use `selectByKey(constant_key)` method. The same method can also be used on List fields which are rendered as Combo boxes.
    
`getComponent("cg_combo_1").selectByKey("item_1");`  
  
In order to select the same item that is selected in list_field_1 in list_field_2, the following code snippet may be used:  
  
`getComponent("list_field_2").value = getComponent("list_field_1").value;`  
  
In order to check if a certain item is selected, `key` of a ListItem can be used. Such usage is examplified below:  
  
    if (getComponent("city_field").value.key == "06") {
        warn("Selected city is: Ankara");
    }