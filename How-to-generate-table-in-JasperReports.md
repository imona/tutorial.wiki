   Hi,
Before , we can generate report for entity. You can look in [here](https://github.com/imona/tutorial/wiki/JasperReports-Tutorial-Gold-Edition). But now, we can generate report without entity. You are free than old. </br> Example</br>

```java
var dataSelected = getComponent("IMONA_TRANSIENT_TABLE1").value;//dataSelected is array. we took map in the array
var params = ["": ""];
params.put("mytable", dataSelected); //we are have to use "mytable" in jasper
openReportPage('tas', params);
```
   We generate a new Report. You can download in [here](https://github.com/imona/tutorial/tree/master/Report%20Application%20%26%20File%20Field%20Sample) and you can review. We added new fields and new parameters for normal page and table. You must review parameter in table carefully. Because here is complex. Maybe you review xml tab. You better understand. 