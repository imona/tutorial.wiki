User data Rest API can be used to query users, roles and departments of an organization from the Imona platform.

## Authentication method  
Basic authentication is used. Provide your username & password in each request.  

## Services  
### List Users Service
**Service URL:** /rest/users  
**Method:** GET  
**Description:** Returns all users of the organization. 

Response example:
    
    [
        {id=eaaaaa13@asfas.com, name=Emre Aydın}, 
        {id=imona1@imona1.com, name=imona1 imona1}
    ]   
  
`id` is the value held in DB, `name` will be shown to the user of the app.  
  
------------
  
### List Departments Service
**Service URL:** /rest/departments  
**Method:** GET  
**Description:** Returns all departments of the organization. 

Response example:
    
    [
        {id=departman, name=Departman}, 
        {id=departman3, name=Departman 3}
    ]   
  
`id` is the value held in DB, `name` will be shown to the user of the app.
  
------------
  
### List Roles Service
**Service URL:** /rest/roles  
**Method:** GET  
**Description:** Returns all roles of the organization. 

Response example:
    
    [
        {id=admin, name=Admin}, 
        {id=role_2, name=Role 2}
    ]   
  
`id` is the value held in DB, `name` will be shown to the user of the app.
