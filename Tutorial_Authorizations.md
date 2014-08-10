Authorization system of the ImonaCloud platform uses the terms `Resources`, `Applications`, `Groups` and `Roles`.

Basically, all basic permissions (which are called `Embedded Resources`), applications of organizations, entities of applications and fields of entities are called resources.

A role can contain specific resources. Roles can be created to satisfy the needs.
Groups can also have resources, but only application permissions can be given to the groups.

There are basically 4 types of resources:

### 1 - Embedded Resources

- **editPanel.developer**: Developer resource. This resource is required to edit any application such as creating entities, fields, menu items etc.

Editing an application is only possible if the application **is not downloaded from the marketplace**, and both the **logged in user and his organization have the `editPanel.developer` permission**. Without `editPanel.developer` resource, only `Lists` and `ListItems` menus are available to the user.

- **dashboard.edit** : Resource needed to edit the dashboards.
- **report.edit** : Resource needed to edit the reports.
- **audit.view** : Resource needed to view the audits.
- **layout.edit** : Resource needed to edit the layout. Developer tools - Edit Layout option is available only if this permission is granted to the user.
- **addnewapplication.edit** : Resource needed to create a new application on Atelier page. Add button is available only if this permission is granted to the user.
- **installAppFromScript** : Resource needed to install a new application using an application script (an .imona file) on `Your Apps` page.
- **userManagement** : Resource needed to add/edit/delete users. `User`, `Groups` and `Roles` under `Manage` menu is only available if this permission is granted to the user.

### 2 - Applications

As previously mentioned, Applications are also resources and access to them can be given to the groups or roles. A user cannot use the applications which are not a given resource to at least one of his groups/roles. Application permissions can be managed under `Manage` - `Groups` and `Manage` - `Roles` tab.

### 3 - Entities

Entities have 3 permission levels: **Editable, Read-Only and Hidden**.

By default, if a user has an application as resource, he also has edit permission to all entities of this application. This permissions can be restricted by two resources:
- **\<appname\>.\<entityname\>.view** : If the user has this resource, he can only view the entity but cannot edit its contents.

- **\<appname\>.\<entityname\>.hidden** : If the user has this resource, he cannot view or edit this entity's contents.

### 4 - Fields

Like entities, fields also have 3 permission levels: **Editable, Read-Only and Hidden**.

By default, if a user has an application as resource, he also has edit permission to all fields of all entities of this application. This permissions can be restricted by two resources:
- **\<appname\>.\<entityname\>.\<fieldname\>.view** : If the user has this resource, he can only view the field in this entity but cannot edit its contents, it will be disabled.

- **\<appname\>.\<entityname\>.\<fieldname\>.hidden** : If the user has this resource, this field will be hidden to the user.