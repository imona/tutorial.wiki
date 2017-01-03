   Hi,
Before , we can generate report for entity. You can look in [here](https://github.com/imona/tutorial/wiki/JasperReports-Tutorial-Gold-Edition). But now, we can generate report without entity. You are free than old. </br> Example</br>

```java
var dataSelected = getComponent("IMONA_TRANSIENT_TABLE1").value;//dataSelected is array. we took map in the array
var params = ["": ""];
params.put("mytable", dataSelected); //we are have to use "mytable" in jasper
openReportPage('tas', params);
```
   We generate a new Report. You can download in [here](https://github.com/imona/tutorial/tree/master/Report%20Application%20%26%20File%20Field%20Sample) and you can review. We added new fields and new parameters for normal page and table. You must review parameter in table carefully. Because here is complex. Maybe you review xml tab. You better understand. 
* Main Page <br/>
[![Report.jpg](https://s29.postimg.org/xdro2qsvb/Report.jpg)](https://postimg.org/image/b1tv9ctr7/)<br/>
* Table Page<br/>
[![table.jpg](https://s23.postimg.org/972myz33f/table.jpg)](https://postimg.org/image/y0c6zmm3r/)<br/>