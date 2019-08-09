ldap.is.enabled : [true, false] //Depricated   
secured.rest.authentication.mode : [basic, ldap, rest] //Default is "basic"   

1- You created a rest service and turned "secured" checkbox as enabled .  
2- You want to specify the authentication scheme for your rest .   
3- You need to go to organization database and open "imona_property" table for editing then follow from the choices before.  
# Basic Authentication :  
Make sure that the next two properties are deleted or if exists has the next values :   
**imona_property name >> value**  
```javascript
ldap.is.enabled >> false  
secured.rest.authentication.mode >> basic  
```  

# LDAP Authentication :  
**imona_property name >> value**  
```javascript 
ldap.is.enabled >> true   
secured.rest.authentication.mode >> ldap  
ldap.url >>  ldap://ldap.jumpcloud.com
ldap.security.authentication >> uid=mmasri,ou=Users,o=5bb4fab0d7da995a497ef10e,dc=jumpcloud,dc=com
ldap.security.principle >> uid=mmasri,ou=Users,o=5bb4fab0d7da995a497ef10e,dc=jumpcloud,dc=com
ldap.security.credentials >> 123qweASD!
ldap.search.name >> ou=Users,o=5bb4fab0d7da995a497ef10e,dc=jumpcloud,dc=com
ldap.user.search.filter >> (uid={0})
```  
 
# 3rd Party rest service authentication  :  
**imona_property name >> value**  
```javascript 
ldap.is.enabled >> false   
secured.rest.authentication.mode >> rest    
authenticator.rest.request.body.pattern >> {"user_name" : "usernameVal", "user_password" : "passwordVal"}
authenticator.rest.request.header.password >> encryptedpassword
authenticator.rest.request.header.username >> username
authenticator.rest.response.authenticated.pattern >>  "user_name":"usernameVal","active":"1"
authenticator.rest.url >> http://test.domain.com.tr/login/
```    

# Token based authentication :  
1- Using MVEL script you can generate Token and set it as a secured cookie in the client's browser. 
```javascript 
 var cookieVal = "accessToken=" + userOrganizationUtils().createUserAccessToken(username) + "; HttpOnly;Secure";
  httpServletResponse.setHeader("Set-Cookie", cookieVal);
```    

2-All followed API calls will have in their header a cookie value contains the TOKEN . and this will be enough to get authenticated . so in this step you actually dont have to do anything :)  

