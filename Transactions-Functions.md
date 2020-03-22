# 1. Add transaction
## 1.1. Transaction OUT

### 1.1.1. If payer is IN payment
* they have to pay an amount, and will receive the cash back

- Path: 
https://moneyxiaolin.herokuapp.com/trans/add
- Method : **POST**
- Header: 
* 1.  Content-type: application/json
* 1.  Money-Xiaolin-Auth: token_here....

- Body: type json
+ members: this is list of ids member in Note

```json
{
	
	"data" : {
		"note": "5e71e0507c4f327eb7f899cf",
		"type": "OUT",
		"title": "Matxa lanh manh",
		"description": "mat xa tai 285 CMT8",
		"value": 1400000,
		"payer": "5e6b3e6383564121e7d8804b",
		"payments": [
				{
					"user": "5e6b3e6383564121e7d8804b",
					"payment": 700000
				},
				{
					"user": "5e6b4618746f5d28e8823253",
					"payment": 700000
				}
				
			]
		
	}
}
```

- Response:
```json
{
    "trans": {
        "value": 1400000,
        "status": "CREATED",
        "deleted": false,
        "_id": "5e74909348201d1fd1064332",
        "note": "5e71e0507c4f327eb7f899cf",
        "type": "OUT",
        "title": "Matxa lanh manh",
        "description": "mat xa tai 285 CMT8",
        "payer": "5e6b3e6383564121e7d8804b",
        "payments": [
            {
                "payment": 700000,
                "remain": 700000,
                "_id": "5e74909348201d1fd1064333",
                "user": "5e6b3e6383564121e7d8804b",
                "type": "CASHBACK"
            },
            {
                "payment": 700000,
                "remain": -700000,
                "_id": "5e74909348201d1fd1064334",
                "user": "5e6b4618746f5d28e8823253",
                "type": "DEBT"
            }
        ],
        "createdBy": "5e6b3e6383564121e7d8804b",
        "created_at": "2020-03-20T09:44:51.107Z",
        "updated_at": "2020-03-20T09:44:51.107Z",
        "__v": 0
    }
}
```

### 1.1.2. If payer is NOT IN payments
* they do not pay anything, so they will receive 100% amount what they paid for others.

- Body: type json
+ members: this is list of ids member in Note

```json
{
	
	"data" : {
		"note": "5e71e0507c4f327eb7f899cf",
		"type": "OUT",
		"title": "Matxa lanh manh",
		"description": "mat xa tai 285 CMT8",
		"value": 1400000,
		"payer": "5e6b3e6383564121e7d8804b",
		"payments": [
				{
					"user": "5e6b3e6383564121e7d8804b",
					"payment": 0 // it means they do not join this transaction
				},
				{
					"user": "5e6b4618746f5d28e8823253",
					"payment": 700000
				}
				
			]
		
	}
}
```

- Response:
```json
{
    "trans": {
        "value": 1400000,
        "status": "CREATED",
        "deleted": false,
        "_id": "5e74909348201d1fd1064332",
        "note": "5e71e0507c4f327eb7f899cf",
        "type": "OUT",
        "title": "Matxa lanh manh",
        "description": "mat xa tai 285 CMT8",
        "payer": "5e6b3e6383564121e7d8804b",
        "payments": [
            {
                "payment": 0, //this mean they do not join this transaction, but they paid for this
                "remain": 1400000, // so they will receive 100% paid amount from others
                "_id": "5e74909348201d1fd1064333",
                "user": "5e6b3e6383564121e7d8804b",
                "type": "CASHBACK"
            },
            {
                "payment": 1400000,
                "remain": -1400000,
                "_id": "5e74909348201d1fd1064334",
                "user": "5e6b4618746f5d28e8823253",
                "type": "DEBT"
            }
        ],
        "createdBy": "5e6b3e6383564121e7d8804b",
        "created_at": "2020-03-20T09:44:51.107Z",
        "updated_at": "2020-03-20T09:44:51.107Z",
        "__v": 0
    }
}
```

## 1.2. Transaction IN

# 2. Get transaction
## 2.1. By transaction ID
- Path: https://moneyxiaolin.herokuapp.com/trans/id/5e74ea590d65a105f44d6981
- Method : **GET**
- Header: 
* 1.  Content-type: application/json
* 1.  Money-Xiaolin-Auth: token_here..
- Data response
```json
{
    "trans": {
        "value": 1500000,
        "status": "CREATED",
        "deleted": false,
        "_id": "5e74ea590d65a105f44d6981",
        "note": "5e72503621a2400e94564d1e",
        "type": "OUT",
        "title": "Matxa Yoni",
        "description": "mat xa tai 1285 CMT8",
        "payer": "5e72503621a2400e94564d1e",
        "payments": [
            {
                "payment": 750000,
                "remain": -750000,
                "_id": "5e74ee32c63f82362c88d679",
                "user": "5e6f25bdc7f09f00040e8558",
                "type": "DEBT"
            },
            {
                "payment": 750000,
                "remain": -750000,
                "_id": "5e74ee32c63f82362c88d67a",
                "user": "5e6fa5b588dd5e1294062e8a",
                "type": "DEBT"
            },
            {
                "payment": 0,
                "remain": 1500000,
                "_id": "5e74ee32c63f82362c88d67b",
                "user": "5e72503621a2400e94564d1e",
                "type": "CASHBACK"
            }
        ],
        "createdBy": "5e6fa5b588dd5e1294062e8a",
        "created_at": "2020-03-20T16:07:53.813Z",
        "updated_at": "2020-03-20T16:24:18.029Z",
        "__v": 0
    }
}
```
## 2.2. By Notes ID
- Path: https://moneyxiaolin.herokuapp.com/trans/note/5e72503621a2400e94564d1e
- Method : **GET**
- Header: 
* 1.  Content-type: application/json
* 1.  Money-Xiaolin-Auth: token_here..
- Data response
```json
{
    "trans": [
        {
            "value": 1500000,
            "status": "CREATED",
            "deleted": false,
            "_id": "5e74ea590d65a105f44d6981",
            "note": "5e72503621a2400e94564d1e",
            "type": "OUT",
            "title": "Matxa Yoni",
            "description": "mat xa tai 1285 CMT8",
            "payer": "5e72503621a2400e94564d1e",
            "payments": [
                {
                    "payment": 750000,
                    "remain": -750000,
                    "_id": "5e74ee32c63f82362c88d679",
                    "user": "5e6f25bdc7f09f00040e8558",
                    "type": "DEBT"
                },
                {
                    "payment": 750000,
                    "remain": -750000,
                    "_id": "5e74ee32c63f82362c88d67a",
                    "user": "5e6fa5b588dd5e1294062e8a",
                    "type": "DEBT"
                },
                {
                    "payment": 0,
                    "remain": 1500000,
                    "_id": "5e74ee32c63f82362c88d67b",
                    "user": "5e72503621a2400e94564d1e",
                    "type": "CASHBACK"
                }
            ],
            "createdBy": "5e6fa5b588dd5e1294062e8a",
            "created_at": "2020-03-20T16:07:53.813Z",
            "updated_at": "2020-03-20T16:24:18.029Z",
            "__v": 0
        }
    ]
}
```
# 3. Update transactions
- Path: https://moneyxiaolin.herokuapp.com/trans/update
- Method : **PUT**
- Header: 
* 1.  Content-type: application/json
* 1.  Money-Xiaolin-Auth: token_here....

- Body: type json
```json
{
	
	"data" : {
		"_id": "5e75b496c8f9f63588460943",
		"type": "OUT",
		"title": "Matxa yoni",
		"description": "team building 2nd",
		"value": 1500000,
		"payer": "5e6e2577b51d5900043b05d3",
		"payments": [
				
				{
					"user": "5e6e63d5b0cf180004c05d32",
					"payment": 700000
				},
				{
					"user": "5e6f25bdc7f09f00040e8558",
					"payment": 800000
				}
				
			]
		
	}
}
```
Data response

```json
{
    "trans": {
        "value": 1500000,
        "status": "CREATED",
        "deleted": false,
        "_id": "5e75b496c8f9f63588460943",
        "note": "5e75b223c8f9f63588460923",
        "type": "OUT",
        "title": "Matxa yoni",
        "description": "team building 2nd",
        "payer": "5e6e2577b51d5900043b05d3",
        "payments": [
            {
                "payment": 700000,
                "remain": -700000,
                "_id": "5e75b496c8f9f63588460944",
                "user": "5e6e63d5b0cf180004c05d32",
                "type": "DEBT"
            },
            {
                "payment": 800000,
                "remain": -800000,
                "_id": "5e75b496c8f9f63588460945",
                "user": "5e6f25bdc7f09f00040e8558",
                "type": "DEBT"
            },
            {
                "payment": 0,
                "remain": 1500000,
                "_id": "5e75b496c8f9f63588460946",
                "user": "5e6e2577b51d5900043b05d3",
                "type": "CASHBACK"
            }
        ],
        "createdBy": "5e6e2577b51d5900043b05d3",
        "created_at": "2020-03-21T06:30:46.111Z",
        "updated_at": "2020-03-21T06:30:46.111Z",
        "__v": 0
    }
}
```

