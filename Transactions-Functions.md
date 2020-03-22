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
		"note": "5e76de69fcfbb91a8482ec57",
		"type": "OUT",
		"title": "Cafe vong sung suong",
		"description": "team building 1st",
		"value": 1500000,
		"payer": "5e6e2577b51d5900043b05d3",
		"payments": [
				{
					"user": "5e6e2577b51d5900043b05d3",
					"payment": 500000
				},
				{
					"user": "5e6e63d5b0cf180004c05d32",
					"payment": 500000
				},
				{
					"user": "5e6f25bdc7f09f00040e8558",
					"payment": 500000
				}
				
			]
		
	}
}
```

- Response:
```json
{
    "trans": {
        "value": 1500000,
        "status": "CREATED",
        "deleted": false,
        "_id": "5e76ee559d41801734236973",
        "note": "5e76de69fcfbb91a8482ec57",
        "type": "OUT",
        "title": "Cafe vong sung suong",
        "description": "team building 1st",
        "payer": {
            "_id": "5e6e2577b51d5900043b05d3",
            "fullName": "T. K.D",
            "picture": "https://lh3.googleusercontent.com/a-/AOh14GgdiPx9qke2bjKZLPrB_iATwilG3KQ8zLT5xSgivw=s96-c"
        },
        "payments": [
            {
                "payment": 500000,
                "remain": 1000000,
                "_id": "5e76ee559d41801734236974",
                "user": {
                    "_id": "5e6e2577b51d5900043b05d3",
                    "fullName": "T. K.D",
                    "picture": "https://lh3.googleusercontent.com/a-/AOh14GgdiPx9qke2bjKZLPrB_iATwilG3KQ8zLT5xSgivw=s96-c"
                },
                "type": "CASHBACK"
            },
            {
                "payment": 500000,
                "remain": -500000,
                "_id": "5e76ee559d41801734236975",
                "user": {
                    "_id": "5e6e63d5b0cf180004c05d32",
                    "fullName": "Lnd",
                    "picture": "https://platform-lookaside.fbsbx.com/platform/profilepic/?asid=853979011682836&height=50&width=50&ext=1586884819&hash=AeS59M3DAi1wv9Sm"
                },
                "type": "DEBT"
            },
            {
                "payment": 500000,
                "remain": -500000,
                "_id": "5e76ee559d41801734236976",
                "user": {
                    "_id": "5e6f25bdc7f09f00040e8558",
                    "fullName": "X T2 Fate",
                    "picture": "https://lh3.googleusercontent.com/a-/AOh14GjUBcp8DPOAWXRaBbTUcnATNTIt5viK7R-wT-XI=s96-c"
                },
                "type": "DEBT"
            }
        ],
        "createdBy": {
            "_id": "5e6e2577b51d5900043b05d3",
            "fullName": "T. K.D",
            "picture": "https://lh3.googleusercontent.com/a-/AOh14GgdiPx9qke2bjKZLPrB_iATwilG3KQ8zLT5xSgivw=s96-c"
        },
        "created_at": "2020-03-22T04:49:25.857Z",
        "updated_at": "2020-03-22T04:49:25.857Z",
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
		"note": "5e76de69fcfbb91a8482ec57",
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

- Response:
```json
{
    "trans": {
        "value": 1500000,
        "status": "CREATED",
        "deleted": false,
        "_id": "5e76ec87a9d13031bcf37da8",
        "note": "5e76de69fcfbb91a8482ec57",
        "type": "OUT",
        "title": "Matxa yoni",
        "description": "team building 2nd",
        "payer": {
            "_id": "5e6e2577b51d5900043b05d3",
            "fullName": "T. K.D",
            "picture": "https://lh3.googleusercontent.com/a-/AOh14GgdiPx9qke2bjKZLPrB_iATwilG3KQ8zLT5xSgivw=s96-c"
        },
        "payments": [
            {
                "payment": 700000, // user payment
                "remain": -700000, // this is remain amount, if if is negative, it means this user have to pay more in the future
                "_id": "5e76ec87a9d13031bcf37da9",
                "user": {
                    "_id": "5e6e63d5b0cf180004c05d32",
                    "fullName": "Lnd",
                    "picture": "https://platform-lookaside.fbsbx.com/platform/profilepic/?asid=853979011682836&height=50&width=50&ext=1586884819&hash=AeS59M3DAi1wv9Sm"
                },
                "type": "DEBT" // mark this payment is a debt amount
            },
            {
                "payment": 800000,
                "remain": -800000,
                "_id": "5e76ec87a9d13031bcf37daa",
                "user": {
                    "_id": "5e6f25bdc7f09f00040e8558",
                    "fullName": "X T2 Fate",
                    "picture": "https://lh3.googleusercontent.com/a-/AOh14GjUBcp8DPOAWXRaBbTUcnATNTIt5viK7R-wT-XI=s96-c"
                },
                "type": "DEBT"
            },
            {
                "payment": 0,
                "remain": 1500000,
                "_id": "5e76ec87a9d13031bcf37dab",
                "user": {
                    "_id": "5e6e2577b51d5900043b05d3",
                    "fullName": "T. K.D",
                    "picture": "https://lh3.googleusercontent.com/a-/AOh14GgdiPx9qke2bjKZLPrB_iATwilG3KQ8zLT5xSgivw=s96-c"
                },
                "type": "CASHBACK" // this user does not use any amount is transaction, but they paid for it.
            }
        ],
        "createdBy": {
            "_id": "5e6e2577b51d5900043b05d3",
            "fullName": "T. K.D",
            "picture": "https://lh3.googleusercontent.com/a-/AOh14GgdiPx9qke2bjKZLPrB_iATwilG3KQ8zLT5xSgivw=s96-c"
        },
        "created_at": "2020-03-22T04:41:43.654Z",
        "updated_at": "2020-03-22T04:41:43.654Z",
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

