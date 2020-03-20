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
		"_id": "5e746613e6089e60e3c1293d",
		"title": "Matxa lanh manh",
		"description": "mat xa tai 285 CMT8",
		"value": 1500000,
		"payer": "5e6b3e6383564121e7d8804b",
		"payments": [
				{
					"user": "5e6b45818be76e28651e7e6f"
				},
				{
					"user": "5e6b4618746f5d28e8823253"
				},
				{
					"user": "5e71f1c5ac866115f4544217"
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
        "_id": "5e746613e6089e60e3c1293d",
        "note": "5e71e0507c4f327eb7f899cf",
        "type": "OUT",
        "title": "Matxa lanh manh",
        "description": "mat xa tai 285 CMT8",
        "payer": "5e6b3e6383564121e7d8804b",
        "payments": [
            {
                "payment": 0,
                "remain": 0,
                "_id": "5e74664ce6089e60e3c12940",
                "user": "5e6b45818be76e28651e7e6f"
            },
            {
                "payment": 0,
                "remain": 0,
                "_id": "5e74664ce6089e60e3c12941",
                "user": "5e6b4618746f5d28e8823253"
            },
            {
                "payment": 0,
                "remain": 0,
                "_id": "5e74664ce6089e60e3c12942",
                "user": "5e71f1c5ac866115f4544217"
            }
        ],
        "createdBy": "5e6b3e6383564121e7d8804b",
        "updatedBy": "5e6b3e6383564121e7d8804b",
        "created_at": "2020-03-20T06:43:31.688Z",
        "updated_at": "2020-03-20T06:44:28.403Z",
        "__v": 0
    }
}
```

# 3. Complete transaction
## 3.1. If payer is IN payment
* they have to pay an amount, and will receive the cash back

- Path: https://moneyxiaolin.herokuapp.com/trans/complete
- Method : **PUT**
- Header: 
* 1.  Content-type: application/json
* 1.  Money-Xiaolin-Auth: token_here....

- Body: type json
```json
{
	
	"data" : {
		"_id": "5e74670fe6089e60e3c12947",
		"title": "Matxa lanh manh",
		"description": "mat xa tai 285 CMT8",
		"value": 1200000,
		"payer": "5e6b3e6383564121e7d8804b",
		"payments": [
				{
					"user": "5e6b3e6383564121e7d8804b",
					"payment": 700000
				},
				{
					"user": "5e6b4618746f5d28e8823253",
					"payment": 500000
				}
				
			]
		
	}
}
```

- Data response:
```json
{
    "trans": {
        "value": 1200000,
        "status": "COMPLETED",
        "deleted": false,
        "_id": "5e74670fe6089e60e3c12947",
        "note": "5e71e0507c4f327eb7f899cf",
        "type": "OUT",
        "title": "Matxa lanh manh",
        "description": "mat xa tai 285 CMT8",
        "payer": "5e6b3e6383564121e7d8804b",
        "payments": [
            {
                "payment": 700000,
                "remain": 500000,
                "_id": "5e746747e6089e60e3c1294a",
                "user": "5e6b3e6383564121e7d8804b",
                "type": "CASHBACK"
            },
            {
                "payment": 500000,
                "remain": -500000,
                "_id": "5e746747e6089e60e3c1294b",
                "user": "5e6b4618746f5d28e8823253",
                "type": "DEBT"
            }
        ],
        "createdBy": "5e6b3e6383564121e7d8804b",
        "updatedBy": "5e6b3e6383564121e7d8804b",
        "created_at": "2020-03-20T06:47:43.015Z",
        "updated_at": "2020-03-20T06:48:39.243Z",
        "__v": 0
    }
}
```

## 3.2. If payer is NOT IN payments
* they do not pay anything, so they will receive 100% amount what they paid for others.

- Path: https://moneyxiaolin.herokuapp.com/trans/complete
- Method : **PUT**
- Header: 
* 1.  Content-type: application/json
* 1.  Money-Xiaolin-Auth: token_here....

- Body: type json
```json
{
	
	"data" : {
		"_id": "5e746613e6089e60e3c1293d",
		"title": "Matxa lanh manh",
		"description": "mat xa tai 285 CMT8",
		"value": 1800000,
		"payer": "5e6b3e6383564121e7d8804b",
		"payments": [
				{
					"user": "5e6b45818be76e28651e7e6f",
					"payment": 700000
				},
				{
					"user": "5e6b4618746f5d28e8823253",
					"payment": 500000
				},
				{
					"user": "5e71f1c5ac866115f4544217",
					"payment": 600000
				}
				
			]
		
	}
}
```

- Data response:
```json
{
    "trans": {
        "value": 1800000,
        "status": "COMPLETED",
        "deleted": false,
        "_id": "5e746613e6089e60e3c1293d",
        "note": "5e71e0507c4f327eb7f899cf",
        "type": "OUT",
        "title": "Matxa lanh manh",
        "description": "mat xa tai 285 CMT8",
        "payer": "5e6b3e6383564121e7d8804b",
        "payments": [
            {
                "payment": 700000,
                "remain": -700000,
                "_id": "5e7466a7e6089e60e3c12943",
                "user": "5e6b45818be76e28651e7e6f",
                "type": "DEBT"
            },
            {
                "payment": 500000,
                "remain": -500000,
                "_id": "5e7466a7e6089e60e3c12944",
                "user": "5e6b4618746f5d28e8823253",
                "type": "DEBT"
            },
            {
                "payment": 600000,
                "remain": -600000,
                "_id": "5e7466a7e6089e60e3c12945",
                "user": "5e71f1c5ac866115f4544217",
                "type": "DEBT"
            },
            {
                "payment": 0,
                "remain": 1800000,
                "_id": "5e7466a7e6089e60e3c12946",
                "user": "5e6b3e6383564121e7d8804b",
                "type": "CASHBACK"
            }
        ],
        "createdBy": "5e6b3e6383564121e7d8804b",
        "updatedBy": "5e6b3e6383564121e7d8804b",
        "created_at": "2020-03-20T06:43:31.688Z",
        "updated_at": "2020-03-20T06:45:59.815Z",
        "__v": 0
    }
}
```