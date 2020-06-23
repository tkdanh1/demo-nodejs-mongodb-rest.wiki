# 1. Add new Note
- Design:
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
        "totalRemain": 0,
        "_id": "5e76de69fcfbb91a8482ec57", // this is noteID
        "name": "Team building",
        "description": " Farmi building",
        "members": [
            {
                "isLeft": false, // if False: user is available in Note, if True, user has left Note
                "totalPayment": 0,
                "totalRemain": 0,
                "_id": "5e76de69fcfbb91a8482ec58", // this is ID of item in members list
                "user": {
                    "_id": "5e6e2577b51d5900043b05d3", // this is UserID
                    "fullName": "T. K.D",
                    "picture": "https://lh3.googleusercontent.com/a-/AOh14GgdiPx9qke2bjKZLPrB_iATwilG3KQ8zLT5xSgivw=s96-c"
                }
            },
            {
                "isLeft": false,
                "totalPayment": 0,
                "totalRemain": 0,
                "_id": "5e76de69fcfbb91a8482ec59",
                "user": {
                    "_id": "5e6e63d5b0cf180004c05d32",
                    "fullName": "Lnd",
                    "picture": "https://platform-lookaside.fbsbx.com/platform/profilepic/?asid=853979011682836&height=50&width=50&ext=1586884819&hash=AeS59M3DAi1wv9Sm"
                }
            },
            {
                "isLeft": false,
                "totalPayment": 0,
                "totalRemain": 0,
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

- Design: https://zpl.io/agdR16N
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
            "status": "OPENING",
            "totalCashIn": 0,
            "totalCashOut": 0,
            "totalRemain": 0,
            "_id": "5e79e248cbccda0004822303",
            "members": [
                {
                    "user": {
                        "fullName": "Lnd",
                        "picture": "https://platform-lookaside.fbsbx.com/platform/profilepic/?asid=853979011682836&height=50&width=50&ext=1586884819&hash=AeS59M3DAi1wv9Sm"
                    }
                },
                {
                    "user": {
                        "fullName": "T. K.D",
                        "picture": "https://lh3.googleusercontent.com/a-/AOh14GgdiPx9qke2bjKZLPrB_iATwilG3KQ8zLT5xSgivw=s96-c"
                    }
                },
                {
                    "user": {
                        "fullName": "X T2 Fate",
                        "picture": "https://lh3.googleusercontent.com/a-/AOh14GjUBcp8DPOAWXRaBbTUcnATNTIt5viK7R-wT-XI=s96-c"
                    }
                },
                {
                    "user": {
                        "fullName": "Văn Tiến Tú",
                        "picture": "https://platform-lookaside.fbsbx.com/platform/profilepic/?asid=2792463980822072&height=50&width=50&ext=1586941541&hash=AeSUs6blF2l6dpei"
                    }
                },
                {
                    "user": {
                        "username": "HungVP1",
                        "fullName": "Vu Phi Hung"
                    }
                },
                {
                    "user": {
                        "username": "ahihi01",
                        "fullName": "Ahihi"
                    }
                },
                {
                    "user": {
                        "username": "vantientu",
                        "fullName": "Tu"
                    }
                },
                {
                    "user": {
                        "username": "vantientu",
                        "fullName": "Tu"
                    }
                }
            ],
            "name": "SO GI",
            "created_at": "2020-03-24T10:34:48.086Z",
            "updated_at": "2020-03-24T10:34:48.086Z",
            "userRemainAmount": 400000
        },
        {
            "status": "OPENING",
            "totalCashIn": 0,
            "totalCashOut": 1500000,
            "totalRemain": 0,
            "_id": "5e7cc2722f0fc8392051e757",
            "name": "Team building",
            "description": " Farmi building",
            "members": [
                {
                    "user": {
                        "fullName": "Lnd",
                        "picture": "https://platform-lookaside.fbsbx.com/platform/profilepic/?asid=853979011682836&height=50&width=50&ext=1586884819&hash=AeS59M3DAi1wv9Sm"
                    }
                },
                {
                    "user": {
                        "fullName": "X T2 Fate",
                        "picture": "https://lh3.googleusercontent.com/a-/AOh14GjUBcp8DPOAWXRaBbTUcnATNTIt5viK7R-wT-XI=s96-c"
                    }
                },
                {
                    "user": {
                        "fullName": "T. K.D",
                        "picture": "https://lh3.googleusercontent.com/a-/AOh14GgdiPx9qke2bjKZLPrB_iATwilG3KQ8zLT5xSgivw=s96-c"
                    }
                }
            ],
            "created_at": "2020-03-26T14:55:46.904Z",
            "updated_at": "2020-03-26T14:55:46.904Z",
            "userRemainAmount": 400000
        }
    ]
}
```
## 2.2. By ID note
- Design: https://zpl.io/bl00jL5
- Path: https://moneyxiaolin.herokuapp.com/notes/id/5e76f370869afd24f4864528
- Method : **GET**
- Header: 
+ **Content-type: application/json**
+ **Money-Xiaolin-Auth: token_here....**
- Data response:
```json
{
    "note": {
        "status": "COMPLETED",
        "totalCashIn": 0,
        "totalCashOut": 600000,
        "totalRemain": 0,
        "_id": "5e9f25d89e243f62d7c0f9d8",
        "name": "Farmi team",
        "description": " ae cc ",
        "createdBy": {
            "_id": "5e9efe1cbc61981543cee369",
            "fullName": "Lnd",
            "picture": "https://platform-lookaside.fbsbx.com/platform/profilepic/?asid=853979011682836&height=50&width=50&ext=1590070044&hash=AeSiuY1dk16F5bCY"
        },
        "admin": {
            "_id": "5e9efe1cbc61981543cee369",
            "fullName": "Lnd",
            "picture": "https://platform-lookaside.fbsbx.com/platform/profilepic/?asid=853979011682836&height=50&width=50&ext=1590070044&hash=AeSiuY1dk16F5bCY"
        },
        "created_at": "2020-04-21T16:56:56.847Z",
        "updated_at": "2020-04-23T07:32:27.379Z"
    },
    "members": [
        {
            "isLeft": false,
            "userRemainAmount": 400000,
            "userPaymentAmount": 200000,
            "userPaidAmount": 600000,
            "deleted": false,
            "_id": "5e9f25d89e243f62d7c0f9dc",
            "note": "5e9f25d89e243f62d7c0f9d8",
            "user": {
                "_id": "5e9efe1cbc61981543cee369",
                "fullName": "Lnd",
                "picture": "https://platform-lookaside.fbsbx.com/platform/profilepic/?asid=853979011682836&height=50&width=50&ext=1590070044&hash=AeSiuY1dk16F5bCY"
            },
            "created_at": "2020-04-21T16:56:56.872Z",
            "updated_at": "2020-04-23T07:32:27.403Z",
            "__v": 0
        },
        {
            "isLeft": false,
            "userRemainAmount": -200000,
            "userPaymentAmount": 200000,
            "userPaidAmount": 0,
            "deleted": false,
            "_id": "5e9f25d89e243f62d7c0f9dd",
            "note": "5e9f25d89e243f62d7c0f9d8",
            "user": {
                "_id": "5e9efe05bc61981543cee365",
                "fullName": "danh 1"
            },
            "created_at": "2020-04-21T16:56:56.872Z",
            "updated_at": "2020-04-23T07:32:27.408Z",
            "__v": 0
        },
        {
            "isLeft": false,
            "userRemainAmount": -200000,
            "userPaymentAmount": 200000,
            "userPaidAmount": 0,
            "deleted": false,
            "_id": "5e9f25d89e243f62d7c0f9de",
            "note": "5e9f25d89e243f62d7c0f9d8",
            "user": {
                "_id": "5e9efdffbc61981543cee363",
                "fullName": "danh 2"
            },
            "created_at": "2020-04-21T16:56:56.872Z",
            "updated_at": "2020-04-23T07:32:27.411Z",
            "__v": 0
        },
        {
            "isLeft": false,
            "userRemainAmount": 0,
            "userPaymentAmount": 0,
            "userPaidAmount": 0,
            "deleted": false,
            "_id": "5e9f2ec28bfcaa6d1355df4e",
            "note": "5e9f25d89e243f62d7c0f9d8",
            "user": {
                "_id": "5e9efe0fbc61981543cee367",
                "fullName": "danh 3"
            },
            "created_at": "2020-04-21T17:34:58.292Z",
            "updated_at": "2020-04-21T17:34:58.292Z",
            "__v": 0
        }
    ]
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
	"id": "5e9f25d89e243f62d7c0f9d8",
	"data" : {
		"name": "Anh em cay chuoi update",
		"description": "Update, them thang ml Hung android",
		"members": [
    		{ 
    			"user": "5e9efe1cbc61981543cee369",
    			"isLeft": false,
    			"isNewMember":false
    		},
    		{ 
    			"user": "5e9efe05bc61981543cee365",
    			"isLeft": false,
    			"isNewMember":false
    		},
    		{
    			"user": "5e9efdffbc61981543cee363",
    			"isLeft": true,
    			"isNewMember":false
    		},
    		{
    			"user": "5e9efe0fbc61981543cee367",
    			"isLeft": false,
    			"isNewMember": true
    		}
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
        "status": "OPENING",
        "totalCashIn": 0,
        "totalCashOut": 600000,
        "totalRemain": 0,
        "_id": "5e9f25d89e243f62d7c0f9d8",
        "name": "Farmi team",
        "description": " ae cc ",
        "members": [
            {
                "isLeft": false,
                "totalPayment": 0,
                "totalRemain": 0,
                "deleted": false,
                "_id": "5e9f2ec28bfcaa6d1355df4f",
                "user": "5e9efe1cbc61981543cee369"
            },
            {
                "isLeft": false,
                "totalPayment": 0,
                "totalRemain": 0,
                "deleted": false,
                "_id": "5e9f2ec28bfcaa6d1355df50",
                "user": "5e9efe05bc61981543cee365"
            },
            {
                "isLeft": true,
                "totalPayment": 0,
                "totalRemain": 0,
                "deleted": false,
                "_id": "5e9f2ec28bfcaa6d1355df51",
                "user": "5e9efdffbc61981543cee363"
            },
            {
                "isLeft": false,
                "totalPayment": 0,
                "totalRemain": 0,
                "deleted": false,
                "_id": "5e9f2ec28bfcaa6d1355df52",
                "user": "5e9efe0fbc61981543cee367"
            }
        ],
        "createdBy": "5e9efe1cbc61981543cee369",
        "admin": "5e9efe1cbc61981543cee369",
        "created_at": "2020-04-21T16:56:56.847Z",
        "updated_at": "2020-04-21T16:57:20.254Z",
        "__v": 0
    }
}
```
# 4. Change Note's status: COMPLETED/ CLOSED
Example for Close note / Delete note
- Path: https://moneyxiaolin.herokuapp.com/notes/changeStatus
- Method : **PUT**
- Header: 
+ **Content-type: application/json**
+ **Money-Xiaolin-Auth: token_here....**

** Status: COMPLETED / OPENING / CLOSED
- Body: type json
id : note_id
```json
{
	"id": "5e76f370869afd24f4864528",
	"status": "CLOSED"
}
```
- Data response
```json
{
    "status": "CLOSED"
}
```
# 5. Share Money and Complete Note
* Path https://moneyxiaolin.herokuapp.com/notes/shareMoney/5e9f25d89e243f62d7c0f9d8 // this is noteId
* Request param: noteId (example: 5e9f25d89e243f62d7c0f9d8)
* Method GET
* Authentication required
* Response:
```json
{
    "note": {
        "status": "COMPLETED",
        "totalCashIn": 0,
        "totalCashOut": 600000,
        "totalRemain": 0,
        "_id": "5e9f25d89e243f62d7c0f9d8",
        "name": "Farmi team",
        "description": " ae cc ",
        "createdBy": "5e9efe1cbc61981543cee369",
        "admin": "5e9efe1cbc61981543cee369",
        "created_at": "2020-04-21T16:56:56.847Z",
        "updated_at": "2020-04-23T07:32:27.379Z"
    },
    "members": [
        {
            "isLeft": false,
            "userRemainAmount": 400000,
            "userPaymentAmount": 200000,
            "userPaidAmount": 600000,
            "deleted": false,
            "_id": "5e9f25d89e243f62d7c0f9dc",
            "note": "5e9f25d89e243f62d7c0f9d8",
            "user": {
                "_id": "5e9efe1cbc61981543cee369",
                "fullName": "Lnd",
                "picture": "https://platform-lookaside.fbsbx.com/platform/profilepic/?asid=853979011682836&height=50&width=50&ext=1590070044&hash=AeSiuY1dk16F5bCY"
            },
            "created_at": "2020-04-21T16:56:56.872Z",
            "updated_at": "2020-04-23T07:32:27.403Z",
            "__v": 0
        },
        {
            "isLeft": false,
            "userRemainAmount": -200000,
            "userPaymentAmount": 200000,
            "userPaidAmount": 0,
            "deleted": false,
            "_id": "5e9f25d89e243f62d7c0f9dd",
            "note": "5e9f25d89e243f62d7c0f9d8",
            "user": {
                "_id": "5e9efe05bc61981543cee365",
                "fullName": "danh 1"
            },
            "created_at": "2020-04-21T16:56:56.872Z",
            "updated_at": "2020-04-23T07:32:27.408Z",
            "__v": 0
        },
        {
            "isLeft": false,
            "userRemainAmount": -200000,
            "userPaymentAmount": 200000,
            "userPaidAmount": 0,
            "deleted": false,
            "_id": "5e9f25d89e243f62d7c0f9de",
            "note": "5e9f25d89e243f62d7c0f9d8",
            "user": {
                "_id": "5e9efdffbc61981543cee363",
                "fullName": "danh 2"
            },
            "created_at": "2020-04-21T16:56:56.872Z",
            "updated_at": "2020-04-23T07:32:27.411Z",
            "__v": 0
        },
        {
            "isLeft": false,
            "userRemainAmount": 0,
            "userPaymentAmount": 0,
            "userPaidAmount": 0,
            "deleted": false,
            "_id": "5e9f2ec28bfcaa6d1355df4e",
            "note": "5e9f25d89e243f62d7c0f9d8",
            "user": {
                "_id": "5e9efe0fbc61981543cee367",
                "fullName": "danh 3"
            },
            "created_at": "2020-04-21T17:34:58.292Z",
            "updated_at": "2020-04-21T17:34:58.292Z",
            "__v": 0
        }
    ]
}
```
# 6. Change Note's Admin

- Path: https://moneyxiaolin.herokuapp.com/notes/changeAdmin
- Method : **PUT**
- Header: 
+ **Content-type: application/json**
+ **Money-Xiaolin-Auth: token_here....**


- Body: type json
id : note_id
```json
{
	"id":"5e9f25d89e243f62d7c0f9d8",
	"admin": "5e9efdffbc61981543cee363"
}
```
- Data response
```json
{
    "status": "OPENING",
    "totalCashIn": 0,
    "totalCashOut": -2800000,
    "totalRemain": 0,
    "_id": "5e9f25d89e243f62d7c0f9d8",
    "name": "Farmi team",
    "description": " ae cc ",
    "members": [
        {
            "isLeft": false,
            "totalPayment": 0,
            "totalRemain": 0,
            "deleted": false,
            "_id": "5e9f2ec28bfcaa6d1355df4f",
            "user": {
                "_id": "5e9efe1cbc61981543cee369",
                "fullName": "Lnd",
                "picture": "https://platform-lookaside.fbsbx.com/platform/profilepic/?asid=853979011682836&height=50&width=50&ext=1590070044&hash=AeSiuY1dk16F5bCY"
            }
        },
        {
            "isLeft": false,
            "totalPayment": 0,
            "totalRemain": 0,
            "deleted": false,
            "_id": "5e9f2ec28bfcaa6d1355df50",
            "user": {
                "_id": "5e9efe05bc61981543cee365",
                "username": "tkdanh1",
                "fullName": "danh 1"
            }
        },
        {
            "isLeft": true,
            "totalPayment": 0,
            "totalRemain": 0,
            "deleted": false,
            "_id": "5e9f2ec28bfcaa6d1355df51",
            "user": {
                "_id": "5e9efdffbc61981543cee363",
                "username": "tkdanh2",
                "fullName": "danh 2"
            }
        },
        {
            "isLeft": false,
            "totalPayment": 0,
            "totalRemain": 0,
            "deleted": false,
            "_id": "5e9f2ec28bfcaa6d1355df52",
            "user": {
                "_id": "5e9efe0fbc61981543cee367",
                "username": "tkdanh3",
                "fullName": "danh 3"
            }
        }
    ],
    "createdBy": "5e9efe1cbc61981543cee369",
    "created_at": "2020-04-21T16:56:56.847Z",
    "updated_at": "2020-06-13T10:39:00.392Z",
    "__v": 1
}
```

# 7. User leave Note

- Path: https://moneyxiaolin.herokuapp.com/notes/left
- Method : **PUT**
- Header: 
+ **Content-type: application/json**
+ **Money-Xiaolin-Auth: token_here....**


- Body: type json
id : note_id
```json
{
	"id":"5e9f25d89e243f62d7c0f9d8" // note id
}
```
- Data response
```json
{
    "note": "5e9f25d89e243f62d7c0f9d8",
    "user": "5e9efe05bc61981543cee365",
    "isLeft": true
}
```

# 8. Kick member Note's by Admin

- Path: https://moneyxiaolin.herokuapp.com/notes/kick
- Method : **PUT**
- Header: 
+ **Content-type: application/json**
+ **Money-Xiaolin-Auth: token_here....**


- Body: type json
id : note_id
```json
{
	"id":"5e9f25d89e243f62d7c0f9d8", // note id
	"user": "5e9efdffbc61981543cee363"
}
```
- Data response
```json
{
    "note": "5e9f25d89e243f62d7c0f9d8",
    "user": "5e9efdffbc61981543cee363",
    "isLeft": true
}
```