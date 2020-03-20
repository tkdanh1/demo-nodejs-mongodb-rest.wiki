# 1. Add transaction
## 1.1. Transaction OUT
- Path: 
https://moneyxiaolin.herokuapp.com/trans/add
- Method : **POST**
- Header: 
1. * 1.  Content-type: application/json
1. * 1.  Money-Xiaolin-Auth: token_here....

- Body: type json
+ members: this is list of ids member in Note

### If payer is in payments
```json
{
	
	"data" : {
		"note": "5e71e0507c4f327eb7f899cf",
		"type": "OUT",
		"title": "Matxa yoni",
		"description": "mat xa tai 285 CMT8",
		"value": 1200000,
		"payer": "5e6b3e6383564121e7d8804b",
		"payments": [
				{
					"user": "5e6b3e6383564121e7d8804b",
					"payment": 400000
				},
				{
					"user": "5e6b45818be76e28651e7e6f",
					"payment": 400000
				},
				{
					"user": "5e6b4618746f5d28e8823253",
					"payment": 400000
				}
				
			]
		
	}
}
```

- Response:
```json
{
    "trans": {
        "value": 1200000,
        "status": "ACTIVE",
        "deleted": false,
        "_id": "5e743d90b0275d3c8edc5374",
        "note": "5e71e0507c4f327eb7f899cf",
        "type": "OUT",
        "title": "Matxa yoni",
        "description": "mat xa tai 285 CMT8",
        "payer": "5e6b3e6383564121e7d8804b",
        "payments": [
            {

                "user": [
                    "5e6b3e6383564121e7d8804b"
                ],
                "payment": 400000,
                "remain": 800000,
                "_id": "5e743d90b0275d3c8edc5375",
                "type": "CASHBACK" // this is payer, so they have cash back
            },
            {
                "user": [
                    "5e6b45818be76e28651e7e6f"
                ],
                "payment": 400000,
                "remain": -400000,
                "_id": "5e743d90b0275d3c8edc5376",
                "type": "DEBT"
            },
            {
                "user": [
                    "5e6b4618746f5d28e8823253"
                ],
                "payment": 400000,
                "remain": -400000,
                "_id": "5e743d90b0275d3c8edc5377",
                "type": "DEBT"
            }
        ],
        "createdBy": "5e6b3e6383564121e7d8804b",
        "created_at": "2020-03-20T03:50:40.305Z",
        "updated_at": "2020-03-20T03:50:40.305Z",
        "__v": 0
    }
}
```

### If payer is NOT in payments, means payer only paid for others
- Body:
```json
{
	
	"data" : {
		"note": "5e71e0507c4f327eb7f899cf",
		"type": "OUT",
		"title": "Matxa lanh manh",
		"description": "mat xa tai 285 CMT8",
		"value": 1200000,
		"payer": "5e6b3e6383564121e7d8804b",
		"payments": [
				{
					"user": "5e6b45818be76e28651e7e6f",
					"payment": 600000
				},
				{
					"user": "5e6b4618746f5d28e8823253",
					"payment": 600000
				}
				
			]
		
	}
}
```
- Data response
```json
{
    "trans": {
        "value": 1200000,
        "status": "ACTIVE",
        "deleted": false,
        "_id": "5e743ed6b0275d3c8edc5378",
        "note": "5e71e0507c4f327eb7f899cf",
        "type": "OUT",
        "title": "Matxa lanh manh",
        "description": "mat xa tai 285 CMT8",
        "payer": "5e6b3e6383564121e7d8804b",
        "payments": [
            {
                "user": [
                    "5e6b45818be76e28651e7e6f"
                ],
                "payment": 600000,
                "remain": -600000,
                "_id": "5e743ed6b0275d3c8edc5379",
                "type": "DEBT"
            },
            {
                "user": [
                    "5e6b4618746f5d28e8823253"
                ],
                "payment": 600000,
                "remain": -600000,
                "_id": "5e743ed6b0275d3c8edc537a",
                "type": "DEBT"
            },
            {
                "user": [
                    "5e6b3e6383564121e7d8804b"
                ],
                "payment": 0, // this means payer is not in payments, so they do not pay anything
                "remain": 1200000, // and others have to cash back to this payer in the future
                "_id": "5e743ed6b0275d3c8edc537b",
                "type": "CASHBACK"
            }
        ],
        "createdBy": "5e6b3e6383564121e7d8804b",
        "created_at": "2020-03-20T03:56:06.957Z",
        "updated_at": "2020-03-20T03:56:06.957Z",
        "__v": 0
    }
}
```
## 1.2. Transaction IN
# 2. Update transactions
