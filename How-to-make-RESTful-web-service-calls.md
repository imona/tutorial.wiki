# GET  
    var result = callRestServiceViaGet(  
        "http://maps.googleapis.com/maps/api/geocode/json?address={address}&sensor={sensor}",  
        ["address" : "1600+Amphitheatre+Parkway,+Mountain+View,+CA", "sensor" : "false"]);  
      
    warn(result.status);  
  
The first parameter to the `callRestServiceViaGet` method is the endpoint URL for the service. This URL may contain placeholders in it (denoted by `{address}` and `{sensor}` in the example), which will be replaced by the corresponding values from the map which you provide as the second argument to the `callRestServiceViaGet` method. The response from the service is returned as a map. Values in the map can be accessed by their keys as shown in the example.  
  
# PUT/POST  
      
    var resp = callRestServiceViaPost("https://www.googleapis.com/urlshortener/v1/url",  
                        ["longUrl": "http://www.google.com/"]);  
                         
    warn(resp); //prints all output parameters in output map
    warn(resp.variable1); //prints the variable1 output parameter in response map
  
`callRestServiceViaPost` is similar to `callRestServiceViaGet`. As a difference, it takes the object to be sent to the service as its second parameter as a map. In the example, a request that contains a longUrl field is sent to the service. The response is again in the form of a map, whose values can be reached by using their keys.  
An optional third parameter to the `callRestServiceViaPost` method takes a map for the URL parameters, which are used to parameterize the URL, as is done for the `callRestServiceViaGet` method. 

# DELETE  
  
    callRestServiceViaDelete('url', urlParametersAsMap);  
  
`callRestServiceViaDelete` is used just like `callRestServiceViaGet`, taking two parameters, one for the URL and one for the URL parameters.  


# Authentication  
All restful service call methods can use authentication by providing a username and a password as their last two parameters as in the example below:  
  
    callRestServiceViaGet('url', urlParametersAsMap, userName, password);  