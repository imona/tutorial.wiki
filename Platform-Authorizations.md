Authorization system of the ImonaCloud platform uses the terms `Platform Abilities`, `Data Restrictions` `Applications`, `Groups` and `Roles`.

Basically, there are 2 main types of authorizations, `Platform Abilities` and `Data Restrictions`. Platform Abilities represents the general authorizations of the platform. Data Restrictions are used to prevent user to access specific resources; applications of organizations, entities of applications and fields of entities.

A role consists of application users and can contain specific resources. Roles provide authorization management for users. Specific authorizations can be given to a group.  

Groups can also have resources, but only application permissions can be given to the groups.

There are basically 4 types of resources:

## 1 - Platform Abilities

- **editPanel.developer**: Developer ability. This ability is required to edit any application such as creating entities, fields, menu items etc.

Editing an application is only possible if the application **is not downloaded from the marketplace**, and both the **logged in user and his organization have the `editPanel.developer` permission**. Without `editPanel.developer` resource, only `Lists` and `ListItems` menus are available to the user.

- **dashboard.edit** : Ability needed to edit the dashboards.
- **report.edit** : Ability needed to edit the reports.
- **audit.view** : Ability needed to view the audits.
- **layout.edit** : Ability needed to edit the layout. Developer tools - Edit Layout option is available only if this permission is granted to the user.
- **addnewapplication.edit** : Ability needed to create a new application on Atelier page. Add button is available only if this permission is granted to the user.
- **installAppFromScript** : Ability needed to install a new application using an application script (an .imona file) on `Your Apps` page.
- **userManagement** : Ability needed to add/edit/delete users. `User`, `Groups` and `Roles` under `Manage` menu is only available if this permission is granted to the user.
- **uninstallApp** :  Ability needed to uninstall an application. Uninstall button is available only if this permission is granted to the user.
- **uploadVideo** : Ability needed to upload a user video. Video upload button is available only if this permission is granted to the user.
- **utilities** : Ability needed to make utilities button available to the user.
- **manage** : Ability needed to make manage button available to the user.
- **orgOptions** : Ability needed to make organization options button available to the user.

## 2 - Data Restrictions

### a - Applications

As previously mentioned, Applications are also resources and access to them can be given to the groups or roles. A user cannot use the applications which are not a given resource to at least one of his groups/roles. Application permissions can be managed under `Manage` - `Groups` and `Manage` - `Roles` tab.

### b - Screens
Screens have 3 permission levels: **Editable, Read-Only and Hidden**.

By default, if a user has an application as resource, he also has edit permission to all entities of this application. This permissions can be restricted by two resources:
- **\<appname\>.\<entityname\>.view** : If the user has this resource, he can only view the entity but cannot edit its contents.

- **\<appname\>.\<entityname\>.hidden** : If the user has this resource, he cannot view or edit this entity's contents.

### c - Fields

Like entities, fields also have 3 permission levels: **Editable, Read-Only and Hidden**.

By default, if a user has an application as resource, he also has edit permission to all fields of all entities of this application. This permissions can be restricted by two resources:
- **\<appname\>.\<entityname\>.\<fieldname\>.view** : If the user has this resource, he can only view the field in this entity but cannot edit its contents, it will be disabled.

- **\<appname\>.\<entityname\>.\<fieldname\>.hidden** : If the user has this resource, this field will be hidden to the user.

### d - Menu Items

Menu Items have 2 permission levels: **Accessible and Hidden**.
By default, if a user has an application as resource, he also has edit permission to all menu items of this application. This permissions can be restricted by two resources:
- **\<appname\>.\<entityname\>.\<menuitemname\>.hidden** : If the user has this resource, this menu item will be hidden to the user.

### e - List Items

List items have 2 permission levels: **AddItem disabled and AddItem enabled**. By default, if a user has an application as resource, he also has edit permission to all list items of this application. This permissions can be restricted by one resource
- **\<appname\>.\<entityname\>.\<listitemname\>.addItem** : If the user has this resource, the plus button to add items will be disabled for the user.

It must be remembered that list items are also fields so field permission levels applies to list items.

### Example

![asdf](https://github.com/bahadirodevci/imonacloud/blob/68bf11f6dfa825b491e8dd00847684f8e1125aaa/imona-explorer/src/main/webapp/VAADIN/themes/imona_custom/screenshots/wiki-authorization_tutorial.jpg)

- Selected Data Restrictions represents restricted access to specific components of the application. i.e. Model.Design.Content Colour Code field is hidden to the users of the role.
- Selected Platform Abilities represents the granted authorizations for the platform. i.e. Adding Applications is allowed for the users of the role.
