### UI Services

Events are mostly vital in a business app and makes users comfortable and eases their job when they are using the business app. In Imona Cloud, we give developers the option to define their own UI services, that these services will turn to an event and run the service when user do a specific action.

Right now, we support **four** basic actions that can be done on an entity page:

* On Load Action: is triggered when an entity page is loaded
* On Edit Action: is triggered when an entity page is in edit mode
* On Submit Action: is triggered when an entity page form is submitted 
* On Add Action: is triggered when an entity page form is created

The beauty in here is, you can write any service you want into these actions. For example, if you want to send a mail or SMS after a form is submitted, simply you write the service into on Submit Action of that entity and all is set.

Of course, you have to be in **Edit Mode** in order to change the structure of an entity page. *(and yes, you are changing the structure when you add an action to the page)* After getting into the edit mode *(click edit layout button in Developer Tools tab)*, *right click* on an empty area of the entity page will show you couple of options to choose and if you look closely, there is a **Services** option at there. Thus, you can click one of the *onLoad*, *onEdit*, *onSubmit*, *onAdd* option and you will be welcomed with a service script editor.

There are various methods available to developer, and you can access those methods by clicking **CTRL+SPACE**. For example;

    //Combobox Selected Item's Caption (Entity combobox, List combobox, transient combobox)
    getComponent('comboboxName').captionForSelectedItem; returns the caption of Selected item.
   
    //List Item Captions
    captionForListItem('listItem')  returns the caption of list item.

    //prompting a message to screen  
    tray('text');
    info('You just submitted the form!'); // this method will directly output a message, stays on-screen for 5 seconds
    warn('This is a warning message'); // this method will directly output a warning message, stays on-screen for 10 seconds
    error('This is an error message'); // this method will directly output an error message, stays on-screen for 15 seconds
    
    //page operations
    openForm('Customer', null);  // this method opens Customer form 
    openForm('Customer', customerObject);  // this method opens Customer form with given object
    openPopup('Customer', customerObject, parentObject, 'relationBetween', height (optional), width (optional));  // opens customer object in popup form, pass the parent object if you want to keep the relationship. You can also input optional height and width parameters.
    closePage();  //closes popup or tab page depending on the current state  

    //form operations
    create('entityName'); //returns you the created entity object 
    save(entity);  
    cancel(); //this method mimics clicking to cancel button in the entity form, retuns to the previous page in breadcrumb navigation  
    saveAndAddAnother();  
    goBackToPreviousPage();  
    logout();  //you log out from the platform. I.e. you can attach this command to a menu

    //accessing the current object on the page
    var name = current.name;     //can access values of the current page with this way as well
    user  //you can access the logged in user
    organization  // you can access the current organization

    //field operations
    setFieldValue('name', 'Mickey'); // this method changes the value of a field with given value
    setFocus('fieldName'); //sets focus to the given component on screen  
    isVisible('fieldName');  
    setVisible('fieldName', visible);  
    setReadOnly('fieldName', visible);  

    //confirmation dialogue
    confirm('your message','onConfirmServiceName','onRejectServiceName');  prompts a confirmation dialogue. If user approves first service is called, 
    else the second service is called. You can define a function in the script window and call them also, like below
    function callmeIfApproved(){  
      info('approved');
    }
    function callmeIfRejected(){  
      info('rejected');
    }
    confirm('your message','onConfirmServiceName','onRejectServiceName')

    //table operations  
    addItem('comboName', 'key', ['', '', '', '', '']);  
    addTableItem('tableName', item);  
    getSelectedValue('embeddedTableName');  
    removeAllItems('embeddedTableName');  
    removeItem('embeddedTableName');  

    //configuring form visibility  
    configureForm(footerButtonsVisible, menubarVisible, breadCrumbVisible); //You can configure the visibility of certain form sections (footer buttons, menubar, breadCrumb). 
    //E.g. configureForm(false, false, false) hides all these sections

    //filtering combobox  
    filterListFieldValues('targetFieldName', 'parentName');  
   
    //db operations  
    find('key', 'entityName');  
    query('Customer', \"from Customer where name = 'emre'\");  
    delete(entity);  
    deleteQuery(\"delete Customer where name = 'emre'\");  

    //email  
    sendEmail('to', 'subject', 'body');  
    sendEmailWithImage('to', 'subject', 'body', 'image');  

    //call a backend service  
    callService('serviceName', requestObject);  

    //date operations  
    addDay('date', 'amount');  
    addMonth('date', 'amount');  
    addYear('date', 'amount');  
    daysBetween2Dates('date1', 'date2');  
    daysInMonth('year', 'month');  
    findMaxDate('date1', 'date2');  
    getDay('date');  
    getMonth('date');  
    getYear('date');  
    time();  
    toDate('dd.MM.yyyy');  
    today();  
    validateAGivenDate('dateString');

    //linkedin methods
    setLinkedinOutputMapping('linkedinFieldName', 'FIRSTNAME,nameField');  
    setLinkedinSearchInputField('linkedinFieldName', 'searchableFieldName');  
    setLinkedinSearchMethod('linkedinFieldName', 'people/companies/jobs');  

    //task management
    task(taskName, description, assignee, dd.mm.yyyy, priority); // assigns a task to the given group. Note that defining a group is end-user responsibility, so developers should not assume organization

    
    //debugging methods
    debug('message');  
    showDebuggingInfo();  
    showRuleExecutionDetails();  


and you can play & learn with those methods to see how powerful they are. There is also a description for each method about how to use them.      

**Not only** pages can run services, but also **buttons** and **comboboxes** in a page can run a service. Simply right clicking on a button, you can define what action will be triggered when the button is clicked. Same as button, you can also right click on a combobox and define what action will be triggered when the combobox value is changed.       
  
### Opening a Report Page 
    openReportPage(tabTitle (String), entityName (String), template (Object), data (List));  
This method is used for opening a report page for a report template you have defined. The first parameter to this method takes the entity name. The second takes the name of the report template. The third parameter takes the data to be viewed by using the template. You can use the **query** method  for retrieving data to be used for the report.  
  
**Example:**  

    openReportPage('Leads', 'LeadsInIstanbul', ('Leads', "from Leads where city = 'Istanbul'"));  


This code snippet queries for the leads who live in Istanbul, and uses the report template named 'LeadsInIstanbul' to view this data.