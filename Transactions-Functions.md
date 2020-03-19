# 1. Add transaction
- Path: 
https://moneyxiaolin.herokuapp.com/trans/add
- Method : **POST**
- Header: 
1. * 1.  Content-type: application/json
1. * 1.  Money-Xiaolin-Auth: token_here....

- Body: type json
+ members: this is list of ids member in Note
```json
{
	
	"data" : {
		"note": "5e71e0507c4f327eb7f899cf",
		"type": "OUT",
		"title": "Matxa yoni",
		"description": "mat xa tai 285 CMT8",
		"value": 800000,
		"equal": true,
		"payments": [
				{
					"user": "5e6b45818be76e28651e7e6f"
				},
				{
					"user": "5e6b3e6383564121e7d8804b"
				}
				
			]
		
	}
}
```

- Response:
```json
{
    "trans": {
        "value": 800000,
        "equal": true,
        "status": "ACTIVE",
        "deleted": false,
        "_id": "5e7341c370101727173b2e0e",
        "note": "5e71e0507c4f327eb7f899cf",
        "type": "OUT",
        "title": "Matxa yoni",
        "description": "mat xa tai 285 CMT8",
        "payments": [
            {
                "user": [
                    "5e6b45818be76e28651e7e6f"
                ],
                "value": 400000,
                "_id": "5e7341c370101727173b2e0f",
                "type": "DEBT"
            },
            {
                "user": [
                    "5e6b3e6383564121e7d8804b"
                ],
                "value": 400000,
                "_id": "5e7341c370101727173b2e10",
                "type": "CASHBACK"
            }
        ],
        "createdBy": "5e6b3e6383564121e7d8804b",
        "created_at": "2020-03-19T09:56:19.533Z",
        "updated_at": "2020-03-19T09:56:19.533Z",
        "__v": 0
    }
}
```
# 2. Update transactions
