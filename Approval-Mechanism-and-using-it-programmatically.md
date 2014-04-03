If there is no approval definition on an entity, records' apprvd value will be defaulted to true, waitingforapproval will be defaulted to false  

If there is approval definition on an entity
Approval status of any record can be accessed through   
`current.waitingforapproval`  (true, if record has been submitted for approval, but not yet approved)  
`current.apprvd`  (true, if record has been approved)  
if both are false, record is not subject to approval  
if both are null, record has not been recorded yet.  

