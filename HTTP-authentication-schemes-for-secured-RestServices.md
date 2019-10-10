# Use-Case : 
Your platform-app has a secured rest-service and you want to specify the authentication scheme for it.   

# Step1 : 
Go to **organization-database** ->  "**imona_property**" table.  


# Step2 :
Choose one of the next schemes and insert into imona_property table the required configuration rows.   
 
## Scheme-1- Basic Authentication :  
Exeute the next SQL statements in **organization-database** :   
```javascript
INSERT INTO [imona_property] VALUES ('ldap.is.enabled', 'false', 0, NULL); //Value Should be 'false'.
INSERT INTO [imona_property] VALUES ('secured.rest.authentication.mode', 'basic', 0, NULL); //Value Should be 'basic'.
```  

## Scheme-2- LDAP Authentication :  
Exeute the next SQL statements in **organization-database** :   
```javascript 
INSERT INTO [imona_property] VALUES ('ldap.is.enabled', 'true', 0, NULL); //Value Should be 'true'.
INSERT INTO [imona_property] VALUES ('secured.rest.authentication.mode', 'ldap', 0, NULL); //Value Should be 'ldap'.
INSERT INTO [imona_property] VALUES ('ldap.url', 'ldap://ldap.jumpcloud.com', 0, NULL);  //Provided By Client Side.
INSERT INTO [imona_property] VALUES ('ldap.security.authentication', 'simple', 0, NULL); //Always put 'simple'
INSERT INTO [imona_property] VALUES ('ldap.security.principle', 'uid=mmasri,ou=Users,dc=jumpcloud,dc=com', 0, NULL);  //Provided By Client Side. 
INSERT INTO [imona_property] VALUES ('ldap.security.credentials', 'encrypted-passord', 0, NULL); //Use imona-cipher App to encrypt the password.
INSERT INTO [imona_property] VALUES ('ldap.search.name', 'ou=Users,dc=jumpcloud,dc=com', 0, NULL); //Provided By Client Side.It represents the search-base, the path where the search look for users. 
INSERT INTO [imona_property] VALUES ('ldap.user.search.filter', '(uid={0})', 0, NULL);// This represents the attribute between LDAP user's properties which contains his Unique-Identifier. It could be also '(sAMAccountName={0})'.
```  
 
## Scheme-3- 3rd Party Rest service authentication (HTTP Method Must Be POST) :  
-If you dont understand this documentation please check the back-end class : com.imona.rest.authenticator.RestAuthenticator .  
-Exeute the next SQL statements in **organization-database** :  
 ```javascript 
INSERT INTO [imona_property] VALUES ('ldap.is.enabled', 'false', 0, NULL); //Value Should be 'false'.
INSERT INTO [imona_property] VALUES ('secured.rest.authentication.mode', 'rest', 0, NULL);  // Value should be 'rest'.
INSERT INTO [imona_property] VALUES ('authenticator.rest.url', 'http://test.domain.com.tr/login/', 0, NULL); //Provided By Client Side.
INSERT INTO [imona_property] VALUES ('authenticator.rest.request.header.username', 'username', 0, NULL); //This represents Basic-Authentication Credentials. Provided By Client Side. 
INSERT INTO [imona_property] VALUES ('authenticator.rest.request.header.password', 'encrypted-passord', 0, NULL); // Provided By Client Side. Use imona-cipher App to encrypt the password.

INSERT INTO [imona_property] VALUES ('authenticator.rest.request.body.pattern', '{"user_name" : "usernameVal", "user_password" : "passwordVal"}', 0, NULL); 
/* 
This property represents the pattern of Http-Request-Body. 
Client side will provide this '{"user_name" : "user12", "user_password" : "1234"}'.
Then you will replace "user12" with the keyword "usernameVal" and replace "1234" with the keyword "passwordVal".
So finally you get this '{"user_name" : "usernameVal", "user_password" : "passwordVal"}' 
*/

INSERT INTO [imona_property] VALUES ('authenticator.rest.response.authenticated.pattern', '"user_name":"usernameVal","active":"1"', 0, NULL);
/*
- This property represents the validation pattern of Http-Response-Body. 
- Client side will return this Example : '{"LoginOutput" : [ { "username" : "user12", "class" : "a" , "active" : "1"} ]}'.
- Client side will prove that having "username" : "user12" and "active" : "1" in the response means the the login succeeded.
- Use this generic-pattern to generate the needed-pattern : "key-1":"value-1","key-2":"value-2",key-3":"value-3",.. 
 So you get  '"user_name":"usernameVal","active":"1"' .
- Then the system will make sure that the response 'active' key has '1' as value. And make sure 'user_name' key has the value of entered username (usernameVal is a keyword)

*/

```    

## Token based authentication :  
- This works beside anyone of previous schemes.  
- You can generate a Token using MVEL script and set it in the client's browser as a secured cookie . 
```javascript 
 var cookieVal = "accessToken=" + userOrganizationUtils().createUserAccessToken(username) + "; HttpOnly;Secure";
  httpServletResponse.setHeader("Set-Cookie", cookieVal);
```    

-Then all followed API requests will automatically have in their header a cookie value contains that TOKEN. 
So this request will automatically be authenticated .   

