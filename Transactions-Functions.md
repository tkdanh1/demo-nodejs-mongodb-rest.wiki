# 1. Add transaction
- Path: 
https://moneyxiaolin.herokuapp.com/trans/add
- Method : **POST**
- Header: 
+ **Content-type: application/json**
+ **Money-Xiaolin-Auth: token_here....**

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
        "subMembers": [
            "5e71f1c5ac866115f4544217"
        ],
        "status": "ACTIVE",
        "deleted": false,
        "_id": "5e7329bc3394550979e15a4d",
        "note": "5e71e0507c4f327eb7f899cf",
        "type": "OUT",
        "title": "Matxa yoni",
        "description": "mat xa tai 285 CMT8",
        "createdBy": "5e6b3e6383564121e7d8804b",
        "created_at": "2020-03-19T08:13:48.292Z",
        "updated_at": "2020-03-19T08:13:48.292Z",
        "__v": 0
    }
}
```
# 2. Update transactions
