## Authentication method  
Basic authentication is used. Provide your username & password in each request.  

## Services

**Service URL:** /rest//task/list/all  
**Method:** GET  
**Description:** Verifies the user's username & password, returns the organization information if successful.  
**Sample response:**  

    [
        {
            "id": "ad84e6b8-f8b2-40f7-b36e-e9aceb9b4dd6",
            "name": "taskName",
            "description": "description",
            "priority": 50,
            "owner": "utkuozdemir@gmail.com",
            "assignee": null,
            "createDate": 1394006188000,
            "dueDate": 1411246800000,
            "parentTaskId": null,
            "attachments": [
                {
                    "id": "5c5c0ed9-53b6-4673-aeb8-2c30003aeecc",
                    "name": "my_entity",
                    "description": "my_entity",
                    "type": "bean",
                    "taskId": "ad84e6b8-f8b2-40f7-b36e-e9aceb9b4dd6",
                    "url": null
                }
            ]
        }
    ]