# 1. Add new Note
- Path: 
https://moneyxiaolin.herokuapp.com/notes/add
- Method : **POST**
- Header: 
+ **Content-type: application/json**
+ **Money-Xiaolin-Auth: token_here....**

- Body: type json
+ members: this is list of ids member in Note
```json
{
    "data": {
    	"name": "Bia om",
    	"description": " Om cc ",
    	"members": [
    		{ "user": "5e6e2577b51d5900043b05d3" },
    		{ "user": "5e6e63d5b0cf180004c05d32" },
    		{ "user": "5e6f25bdc7f09f00040e8558" }
    	],
    	"status": "OPENING"
    	
    }
}
```

- Response:
```json
{
    "note": {
        "transactions": [],
        "status": "OPENING",
        "totalCashIn": 0,
        "totalCashOut": 0,
        "remainAmount": 0,
        "_id": "5e75aec2b1266826d4997703",
        "name": "Bia om",
        "description": " Om cc ",
        "members": [
            {
                "_id": "5e75aec2b1266826d4997704",
                "user": "5e6e2577b51d5900043b05d3"
            },
            {
                "_id": "5e75aec2b1266826d4997705",
                "user": "5e6e63d5b0cf180004c05d32"
            },
            {
                "_id": "5e75aec2b1266826d4997706",
                "user": "5e6f25bdc7f09f00040e8558"
            },
            {
                "_id": "5e75aec2b1266826d4997707"
            }
        ],
        "createdBy": "5e6e2577b51d5900043b05d3",
        "admin": "5e6e2577b51d5900043b05d3",
        "created_at": "2020-03-21T06:05:54.888Z",
        "updated_at": "2020-03-21T06:05:54.888Z",
        "__v": 0
    }
}
```
# 2. Get Notes

## 2.1. By user logging in
- Path: https://moneyxiaolin.herokuapp.com/notes/me
- Method : **GET**
- Header: 
+ **Content-type: application/json**
+ **Money-Xiaolin-Auth: token_here....**

- Response:
```json
{
    "notes": [
        {
            "transactions": [],
            "status": "OPENING",
            "totalCashIn": 0,
            "totalCashOut": 0,
            "remainAmount": 0,
            "_id": "5e75aec2b1266826d4997703",
            "name": "Bia om",
            "description": " Om cc ",
            "members": [
                {
                    "_id": "5e75aec2b1266826d4997704",
                    "user": {
                        "fullName": "T. K.D",
                        "picture": "https://lh3.googleusercontent.com/a-/AOh14GgdiPx9qke2bjKZLPrB_iATwilG3KQ8zLT5xSgivw=s96-c"
                    }
                },
                {
                    "_id": "5e75aec2b1266826d4997705",
                    "user": null
                },
                {
                    "_id": "5e75aec2b1266826d4997706",
                    "user": null
                },
                {
                    "_id": "5e75aec2b1266826d4997707"
                }
            ],
            "createdBy": {
                "fullName": "T. K.D",
                "picture": "https://lh3.googleusercontent.com/a-/AOh14GgdiPx9qke2bjKZLPrB_iATwilG3KQ8zLT5xSgivw=s96-c"
            },
            "admin": {
                "fullName": "T. K.D",
                "picture": "https://lh3.googleusercontent.com/a-/AOh14GgdiPx9qke2bjKZLPrB_iATwilG3KQ8zLT5xSgivw=s96-c"
            },
            "created_at": "2020-03-21T06:05:54.888Z",
            "updated_at": "2020-03-21T06:05:54.888Z",
            "__v": 0
        }
    ]
}
```
## 2.2. By ID note
- Path: https://moneyxiaolin.herokuapp.com/notes/id/5e72503621a2400e94564d1e
- Method : **GET**
- Header: 
+ **Content-type: application/json**
+ **Money-Xiaolin-Auth: token_here....**
- Data response:
```json
{
    "notes": {
        "transactions": [],
        "status": "OPENING",
        "totalCashIn": 0,
        "totalCashOut": 0,
        "remainAmount": 0,
        "_id": "5e75aec2b1266826d4997703",
        "name": "Bia om",
        "description": " Om cc ",
        "members": [
            {
                "_id": "5e75aec2b1266826d4997704",
                "user": {
                    "fullName": "T. K.D",
                    "picture": "https://lh3.googleusercontent.com/a-/AOh14GgdiPx9qke2bjKZLPrB_iATwilG3KQ8zLT5xSgivw=s96-c"
                }
            },
            {
                "_id": "5e75aec2b1266826d4997705",
                "user": {
                    "fullName": "Lnd",
                    "picture": "https://platform-lookaside.fbsbx.com/platform/profilepic/?asid=853979011682836&height=50&width=50&ext=1586884819&hash=AeS59M3DAi1wv9Sm"
                }
            },
            {
                "_id": "5e75aec2b1266826d4997706",
                "user": {
                    "fullName": "X T2 Fate",
                    "picture": "https://lh3.googleusercontent.com/a-/AOh14GjUBcp8DPOAWXRaBbTUcnATNTIt5viK7R-wT-XI=s96-c"
                }
            },
            {
                "_id": "5e75aec2b1266826d4997707"
            }
        ],
        "createdBy": {
            "fullName": "T. K.D",
            "picture": "https://lh3.googleusercontent.com/a-/AOh14GgdiPx9qke2bjKZLPrB_iATwilG3KQ8zLT5xSgivw=s96-c"
        },
        "admin": {
            "fullName": "T. K.D",
            "picture": "https://lh3.googleusercontent.com/a-/AOh14GgdiPx9qke2bjKZLPrB_iATwilG3KQ8zLT5xSgivw=s96-c"
        },
        "created_at": "2020-03-21T06:05:54.888Z",
        "updated_at": "2020-03-21T06:05:54.888Z",
        "__v": 0
    }
}
```
# 3. Update Note
- Path: https://moneyxiaolin.herokuapp.com/notes/update
- Method : **PUT**
- Header: 
+ **Content-type: application/json**
+ **Money-Xiaolin-Auth: token_here....**

- Body: type json

```json
{
	"id": "5e75b223c8f9f63588460923",
	"data" : {
		"name": "Anh em cay chuoi update",
		"description": "update text cc",
		"members": [
    		{ "user": "5e6e2577b51d5900043b05d3" },
    		{ "user": "5e6e63d5b0cf180004c05d32" },
    		{ "user": "5e6f25bdc7f09f00040e8558" }
    	],
		"status": "OPENING",
        "admin": "5e6e2577b51d5900043b05d3"
	}
}
```

- Response:
```json
{
    "note": {
        "transactions": [],
        "status": "OPENING",
        "totalCashIn": 0,
        "totalCashOut": 0,
        "remainAmount": 0,
        "_id": "5e75b223c8f9f63588460923",
        "name": "Anh em cay chuoi update",
        "description": "update text cc",
        "members": [
            {
                "_id": "5e75b246c8f9f63588460928",
                "user": "5e6e2577b51d5900043b05d3"
            },
            {
                "_id": "5e75b246c8f9f63588460929",
                "user": "5e6e63d5b0cf180004c05d32"
            },
            {
                "_id": "5e75b246c8f9f6358846092a",
                "user": "5e6f25bdc7f09f00040e8558"
            }
        ],
        "admin": "5e6e2577b51d5900043b05d3",
        "createdBy": "5e6e2577b51d5900043b05d3",
        "created_at": "2020-03-21T06:20:19.890Z",
        "updated_at": "2020-03-21T06:20:54.713Z",
        "__v": 0
    }
}
```
# 4. Finish Note

- Path: https://moneyxiaolin.herokuapp.com/notes/complete
- Method : **PUT**
- Header: 
+ **Content-type: application/json**
+ **Money-Xiaolin-Auth: token_here....**

- Body: type json
id : note_id
```json
{
	"id": "5e75b223c8f9f63588460923"
}
```
- Data response
```json
{
    "note": {
        "transactions": [
            "5e75b2bac8f9f6358846092e",
            "5e75b2ecc8f9f63588460933",
            "5e75b325c8f9f63588460937",
            "5e75b451c8f9f6358846093b",
            "5e75b472c8f9f6358846093f",
            "5e75b496c8f9f63588460943"
        ],
        "status": "COMPLETED",
        "totalCashIn": 0,
        "totalCashOut": 5500000,
        "remainAmount": 0,
        "_id": "5e75b223c8f9f63588460923",
        "name": "Anh em cay chuoi update",
        "description": "update text cc",
        "members": [
            {
                "_id": "5e75b246c8f9f63588460928",
                "user": "5e6e2577b51d5900043b05d3",
                "totalPayment": 1500000,
                "totalRemain": 4000000
            },
            {
                "_id": "5e75b246c8f9f63588460929",
                "user": "5e6e63d5b0cf180004c05d32",
                "totalPayment": 1900000,
                "totalRemain": -1900000
            },
            {
                "_id": "5e75b246c8f9f6358846092a",
                "user": "5e6f25bdc7f09f00040e8558",
                "totalPayment": 2100000,
                "totalRemain": -2100000
            }
        ],
        "admin": "5e6e2577b51d5900043b05d3",
        "createdBy": "5e6e2577b51d5900043b05d3",
        "created_at": "2020-03-21T06:20:19.890Z",
        "updated_at": "2020-03-21T06:30:46.151Z",
        "__v": 6
    }
}
```
* with each member:
- totalPayment: total payment in all transactions
- totalRemain: total remain amount: If it is negative, member have to pay more. If it is possitive, member will receive amount from others members who has negative amount.
