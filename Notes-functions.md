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
        "_id": "5e76de69fcfbb91a8482ec57", // this is noteID
        "name": "Team building",
        "description": " Farmi building",
        "members": [
            {
                "isLeft": false, // if False: user is available in Note, if True, user has left Note
                "_id": "5e76de69fcfbb91a8482ec58", // this is ID of item in members list
                "user": {
                    "_id": "5e6e2577b51d5900043b05d3", // this is UserID
                    "fullName": "T. K.D",
                    "picture": "https://lh3.googleusercontent.com/a-/AOh14GgdiPx9qke2bjKZLPrB_iATwilG3KQ8zLT5xSgivw=s96-c"
                }
            },
            {
                "isLeft": false,
                "_id": "5e76de69fcfbb91a8482ec59",
                "user": {
                    "_id": "5e6e63d5b0cf180004c05d32",
                    "fullName": "Lnd",
                    "picture": "https://platform-lookaside.fbsbx.com/platform/profilepic/?asid=853979011682836&height=50&width=50&ext=1586884819&hash=AeS59M3DAi1wv9Sm"
                }
            },
            {
                "isLeft": false,
                "_id": "5e76de69fcfbb91a8482ec5a",
                "user": {
                    "_id": "5e6f25bdc7f09f00040e8558",
                    "fullName": "X T2 Fate",
                    "picture": "https://lh3.googleusercontent.com/a-/AOh14GjUBcp8DPOAWXRaBbTUcnATNTIt5viK7R-wT-XI=s96-c"
                }
            }
        ],
        "admin": {
            "_id": "5e6e2577b51d5900043b05d3", // UserID of admin
            "fullName": "T. K.D",
            "picture": "https://lh3.googleusercontent.com/a-/AOh14GgdiPx9qke2bjKZLPrB_iATwilG3KQ8zLT5xSgivw=s96-c"
        },
        "createdBy": "5e6e2577b51d5900043b05d3",
        "created_at": "2020-03-22T03:41:29.462Z",
        "updated_at": "2020-03-22T03:41:29.462Z",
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
            "_id": "5e76de69fcfbb91a8482ec57",
            "name": "Team building",
            "description": " Farmi building",
            "members": [
                {
                    "isLeft": false,
                    "_id": "5e76de69fcfbb91a8482ec58",
                    "user": {
                        "_id": "5e6e2577b51d5900043b05d3",
                        "fullName": "T. K.D",
                        "picture": "https://lh3.googleusercontent.com/a-/AOh14GgdiPx9qke2bjKZLPrB_iATwilG3KQ8zLT5xSgivw=s96-c"
                    }
                },
                {
                    "isLeft": false,
                    "_id": "5e76de69fcfbb91a8482ec59",
                    "user": {
                        "_id": "5e6e63d5b0cf180004c05d32",
                        "fullName": "Lnd",
                        "picture": "https://platform-lookaside.fbsbx.com/platform/profilepic/?asid=853979011682836&height=50&width=50&ext=1586884819&hash=AeS59M3DAi1wv9Sm"
                    }
                },
                {
                    "isLeft": false,
                    "_id": "5e76de69fcfbb91a8482ec5a",
                    "user": {
                        "_id": "5e6f25bdc7f09f00040e8558",
                        "fullName": "X T2 Fate",
                        "picture": "https://lh3.googleusercontent.com/a-/AOh14GjUBcp8DPOAWXRaBbTUcnATNTIt5viK7R-wT-XI=s96-c"
                    }
                }
            ],
            "admin": {
                "_id": "5e6e2577b51d5900043b05d3",
                "fullName": "T. K.D",
                "picture": "https://lh3.googleusercontent.com/a-/AOh14GgdiPx9qke2bjKZLPrB_iATwilG3KQ8zLT5xSgivw=s96-c"
            },
            "createdBy": {
                "_id": "5e6e2577b51d5900043b05d3",
                "fullName": "T. K.D",
                "picture": "https://lh3.googleusercontent.com/a-/AOh14GgdiPx9qke2bjKZLPrB_iATwilG3KQ8zLT5xSgivw=s96-c"
            },
            "created_at": "2020-03-22T03:41:29.462Z",
            "updated_at": "2020-03-22T03:41:29.462Z",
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
        "_id": "5e76de69fcfbb91a8482ec57",
        "name": "Team building",
        "description": " Farmi building",
        "members": [
            {
                "isLeft": false,
                "_id": "5e76de69fcfbb91a8482ec58",
                "user": {
                    "_id": "5e6e2577b51d5900043b05d3",
                    "fullName": "T. K.D",
                    "picture": "https://lh3.googleusercontent.com/a-/AOh14GgdiPx9qke2bjKZLPrB_iATwilG3KQ8zLT5xSgivw=s96-c"
                }
            },
            {
                "isLeft": false,
                "_id": "5e76de69fcfbb91a8482ec59",
                "user": {
                    "_id": "5e6e63d5b0cf180004c05d32",
                    "fullName": "Lnd",
                    "picture": "https://platform-lookaside.fbsbx.com/platform/profilepic/?asid=853979011682836&height=50&width=50&ext=1586884819&hash=AeS59M3DAi1wv9Sm"
                }
            },
            {
                "isLeft": false,
                "_id": "5e76de69fcfbb91a8482ec5a",
                "user": {
                    "_id": "5e6f25bdc7f09f00040e8558",
                    "fullName": "X T2 Fate",
                    "picture": "https://lh3.googleusercontent.com/a-/AOh14GjUBcp8DPOAWXRaBbTUcnATNTIt5viK7R-wT-XI=s96-c"
                }
            }
        ],
        "admin": {
            "_id": "5e6e2577b51d5900043b05d3",
            "fullName": "T. K.D",
            "picture": "https://lh3.googleusercontent.com/a-/AOh14GgdiPx9qke2bjKZLPrB_iATwilG3KQ8zLT5xSgivw=s96-c"
        },
        "createdBy": {
            "_id": "5e6e2577b51d5900043b05d3",
            "fullName": "T. K.D",
            "picture": "https://lh3.googleusercontent.com/a-/AOh14GgdiPx9qke2bjKZLPrB_iATwilG3KQ8zLT5xSgivw=s96-c"
        },
        "created_at": "2020-03-22T03:41:29.462Z",
        "updated_at": "2020-03-22T03:41:29.462Z",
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
        "admin": "5e6e2577b51d5900043b05d3" // user admin can assign to other member, this key is optional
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
        "_id": "5e76de69fcfbb91a8482ec57",
        "name": "Anh em cay chuoi update",
        "description": "update text cc",
        "members": [
            {
                "isLeft": false,
                "_id": "5e76eb4ac1c7c50270079079",
                "user": {
                    "_id": "5e6e2577b51d5900043b05d3",
                    "fullName": "T. K.D",
                    "picture": "https://lh3.googleusercontent.com/a-/AOh14GgdiPx9qke2bjKZLPrB_iATwilG3KQ8zLT5xSgivw=s96-c"
                }
            },
            {
                "isLeft": false,
                "_id": "5e76eb4ac1c7c5027007907a",
                "user": {
                    "_id": "5e6e63d5b0cf180004c05d32",
                    "fullName": "Lnd",
                    "picture": "https://platform-lookaside.fbsbx.com/platform/profilepic/?asid=853979011682836&height=50&width=50&ext=1586884819&hash=AeS59M3DAi1wv9Sm"
                }
            },
            {
                "isLeft": false,
                "_id": "5e76eb4ac1c7c5027007907b",
                "user": {
                    "_id": "5e6f25bdc7f09f00040e8558",
                    "fullName": "X T2 Fate",
                    "picture": "https://lh3.googleusercontent.com/a-/AOh14GjUBcp8DPOAWXRaBbTUcnATNTIt5viK7R-wT-XI=s96-c"
                }
            }
        ],
        "admin": {
            "_id": "5e6e2577b51d5900043b05d3",
            "fullName": "T. K.D",
            "picture": "https://lh3.googleusercontent.com/a-/AOh14GgdiPx9qke2bjKZLPrB_iATwilG3KQ8zLT5xSgivw=s96-c"
        },
        "createdBy": "5e6e2577b51d5900043b05d3",
        "created_at": "2020-03-22T03:41:29.462Z",
        "updated_at": "2020-03-22T04:36:26.847Z",
        "__v": 0
    }
}
```
# 4. Complete Note and Share money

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
            "5e76ec23a9d13031bcf37da4",
            "5e76ec87a9d13031bcf37da8",
            "5e76ee559d41801734236973"
        ],
        "status": "COMPLETED",
        "totalCashIn": 0,
        "totalCashOut": 3000000, // total amount for all transactions in this note
        "remainAmount": 0,
        "_id": "5e76de69fcfbb91a8482ec57",
        "name": "Anh em cay chuoi update",
        "description": "update text cc",
        "members": [
            {
                "isLeft": false,
                "_id": "5e76eb4ac1c7c50270079079",
                "user": {
                    "_id": "5e6e2577b51d5900043b05d3",
                    "fullName": "T. K.D",
                    "picture": "https://lh3.googleusercontent.com/a-/AOh14GgdiPx9qke2bjKZLPrB_iATwilG3KQ8zLT5xSgivw=s96-c"
                },
                "totalPayment": 500000,
                "totalRemain": 2500000 // if it is possitive, user will receive this amount from others who have negative amount
            },
            {
                "isLeft": false,
                "_id": "5e76eb4ac1c7c5027007907a",
                "user": {
                    "_id": "5e6e63d5b0cf180004c05d32",
                    "fullName": "Lnd",
                    "picture": "https://platform-lookaside.fbsbx.com/platform/profilepic/?asid=853979011682836&height=50&width=50&ext=1586884819&hash=AeS59M3DAi1wv9Sm"
                },
                "totalPayment": 1200000,
                "totalRemain": -1200000 // if it is negative, this user have to pay more
            },
            {
                "isLeft": false,
                "_id": "5e76eb4ac1c7c5027007907b",
                "user": {
                    "_id": "5e6f25bdc7f09f00040e8558",
                    "fullName": "X T2 Fate",
                    "picture": "https://lh3.googleusercontent.com/a-/AOh14GjUBcp8DPOAWXRaBbTUcnATNTIt5viK7R-wT-XI=s96-c"
                },
                "totalPayment": 1300000,
                "totalRemain": -1300000 // if it is negative, this user have to pay more
            }
        ],
        "admin": {
            "_id": "5e6e2577b51d5900043b05d3",
            "fullName": "T. K.D",
            "picture": "https://lh3.googleusercontent.com/a-/AOh14GgdiPx9qke2bjKZLPrB_iATwilG3KQ8zLT5xSgivw=s96-c"
        },
        "createdBy": "5e6e2577b51d5900043b05d3",
        "created_at": "2020-03-22T03:41:29.462Z",
        "updated_at": "2020-03-22T04:49:25.886Z",
        "__v": 3
    }
}
```
**with each member:**
- totalPayment: total payment in all transactions
- totalRemain: total remain amount: If it is negative, member have to pay more. If it is possitive, member will receive amount from others members who has negative amount.
