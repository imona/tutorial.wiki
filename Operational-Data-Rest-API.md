Operational data Rest API can be used to insert operational data to the Imona platform.

## Authentication method  
Basic authentication is used. Provide your username & password in each request.  

## Services  
**Service URL:** /rest/data/{appShortName}/{entityName}  
**Method:** POST  
**Description:** Inserts the given bean as a DB record to the table for the entity of the specified app. Returns the inserted bean, which now has its embedded fields filled by the platform (such as its id, timestamp etc.)  

The request body contains the bean, which needs to implement the `ImonaBean` interface:  
  
    public Long getId();
    public void setId(Long id);
    public Long getImona_version();
    public void setImona_version(Long imonaVersion);
    public Date getHostts();
    public void setHostts(Date hostts);
    public String getWsid();
    public void setWsid(String wsid);
    public String getUserid();
    public void setUserid(String userId);
    public Boolean getApprvd();
    public void setApprvd(Boolean apprvd);
    public Float getLatitude();
    public void setLatitude(Float latitude);
    public Float getLongitude();
    public void setLongitude(Float longitude);  

These fields are not required to be filled as the request is being made. Some of them (id and hostts) will be filled by the platform in its reponse.