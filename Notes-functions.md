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
            "transactions": [
                {
                    "value": 1500000,
                    "_id": "5e76f72af770e3334cb3b04b",
                    "type": "OUT",
                    "title": "Cafe vong sung suong"
                },
                {
                    "value": 3000000,
                    "_id": "5e76f784f770e3334cb3b04f",
                    "type": "OUT",
                    "title": "Mat xa yoni"
                }
            ],
            "status": "OPENING",
            "totalCashIn": 0,
            "totalCashOut": 4500000,
            "remainAmount": 0,
            "_id": "5e76f370869afd24f4864528",
            "name": "Team building",
            "description": " Farmi building",
            "members": [
                {
                    "isLeft": false,
                    "totalPayment": 1500000,
                    "totalRemain": 3000000,
                    "_id": "5e76f370869afd24f4864529",
                    "user": {
                        "_id": "5e6e2577b51d5900043b05d3",
                        "fullName": "T. K.D",
                        "picture": "https://lh3.googleusercontent.com/a-/AOh14GgdiPx9qke2bjKZLPrB_iATwilG3KQ8zLT5xSgivw=s96-c"
                    }
                },
                {
                    "isLeft": false,
                    "totalPayment": 1500000,
                    "totalRemain": -1500000,
                    "_id": "5e76f370869afd24f486452a",
                    "user": {
                        "_id": "5e6e63d5b0cf180004c05d32",
                        "fullName": "Lnd",
                        "picture": "https://platform-lookaside.fbsbx.com/platform/profilepic/?asid=853979011682836&height=50&width=50&ext=1586884819&hash=AeS59M3DAi1wv9Sm"
                    }
                },
                {
                    "isLeft": false,
                    "totalPayment": 1500000,
                    "totalRemain": -1500000,
                    "_id": "5e76f370869afd24f486452b",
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
            "created_at": "2020-03-22T05:11:12.651Z",
            "updated_at": "2020-03-22T05:28:36.462Z",
            "__v": 2
        }
    ]
}
```
## 2.2. By ID note
- Path: https://moneyxiaolin.herokuapp.com/notes/id/5e76f370869afd24f4864528
- Method : **GET**
- Header: 
+ **Content-type: application/json**
+ **Money-Xiaolin-Auth: token_here....**
- Data response:
```json
{
    "notes": {
        "transactions": [
            {
                "value": 1500000,
                "_id": "5e76f72af770e3334cb3b04b",
                "type": "OUT",
                "title": "Cafe vong sung suong"
            },
            {
                "value": 3000000,
                "_id": "5e76f784f770e3334cb3b04f",
                "type": "OUT",
                "title": "Mat xa yoni"
            }
        ],
        "status": "OPENING",
        "totalCashIn": 0,
        "totalCashOut": 4500000,
        "remainAmount": 0,
        "_id": "5e76f370869afd24f4864528",
        "name": "Team building",
        "description": " Farmi building",
        "members": [
            {
                "isLeft": false,
                "totalPayment": 1500000,
                "totalRemain": 3000000,
                "_id": "5e76f370869afd24f4864529",
                "user": {
                    "_id": "5e6e2577b51d5900043b05d3",
                    "fullName": "T. K.D",
                    "picture": "https://lh3.googleusercontent.com/a-/AOh14GgdiPx9qke2bjKZLPrB_iATwilG3KQ8zLT5xSgivw=s96-c"
                }
            },
            {
                "isLeft": false,
                "totalPayment": 1500000,
                "totalRemain": -1500000,
                "_id": "5e76f370869afd24f486452a",
                "user": {
                    "_id": "5e6e63d5b0cf180004c05d32",
                    "fullName": "Lnd",
                    "picture": "https://platform-lookaside.fbsbx.com/platform/profilepic/?asid=853979011682836&height=50&width=50&ext=1586884819&hash=AeS59M3DAi1wv9Sm"
                }
            },
            {
                "isLeft": false,
                "totalPayment": 1500000,
                "totalRemain": -1500000,
                "_id": "5e76f370869afd24f486452b",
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
        "created_at": "2020-03-22T05:11:12.651Z",
        "updated_at": "2020-03-22T05:28:36.462Z",
        "__v": 2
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
	"id": "5e76f370869afd24f4864528",
	"data" : {
		"name": "Anh em cay chuoi update",
		"description": "Update, them thang ml Hung android",
		"members": [
    		{ 
    			"user": "5e6e2577b51d5900043b05d3",
    			"totalPayment": 1000000,
                        "totalRemain": 2000000
    		},
    		{ 
    			"user": "5e6e63d5b0cf180004c05d32",
    			"totalPayment": 1000000,
                        "totalRemain": -1000000
    		},
    		{
    			"user": "5e6f25bdc7f09f00040e8558",
    			"totalPayment": 1000000,
                        "totalRemain": -1000000
    		},
    		{
    			"user": "5e721ed04b4c1b00049b7ffd", // this is new user has just added to the Note,
    			"totalPayment": 0, // so totalPaymen = 0
                        "totalRemain": 0 // and totalRemain = 0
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
        "transactions": [
            "5e76f72af770e3334cb3b04b",
            "5e76f784f770e3334cb3b04f",
            "5e76fbb4f770e3334cb3b059"
        ],
        "status": "OPENING",
        "totalCashIn": 0,
        "totalCashOut": 3000000,
        "remainAmount": 0,
        "_id": "5e76f370869afd24f4864528",
        "name": "Anh em cay chuoi update",
        "description": "Update, them thang ml Hung android",
        "members": [
            {
                "isLeft": false,
                "totalPayment": 1000000,
                "totalRemain": 2000000,
                "_id": "5e76fc6ff770e3334cb3b05d",
                "user": {
                    "_id": "5e6e2577b51d5900043b05d3",
                    "fullName": "T. K.D",
                    "picture": "https://lh3.googleusercontent.com/a-/AOh14GgdiPx9qke2bjKZLPrB_iATwilG3KQ8zLT5xSgivw=s96-c"
                }
            },
            {
                "isLeft": false,
                "totalPayment": 1000000,
                "totalRemain": -1000000,
                "_id": "5e76fc6ff770e3334cb3b05e",
                "user": {
                    "_id": "5e6e63d5b0cf180004c05d32",
                    "fullName": "Lnd",
                    "picture": "https://platform-lookaside.fbsbx.com/platform/profilepic/?asid=853979011682836&height=50&width=50&ext=1586884819&hash=AeS59M3DAi1wv9Sm"
                }
            },
            {
                "isLeft": false,
                "totalPayment": 1000000,
                "totalRemain": -1000000,
                "_id": "5e76fc6ff770e3334cb3b05f",
                "user": {
                    "_id": "5e6f25bdc7f09f00040e8558",
                    "fullName": "X T2 Fate",
                    "picture": "https://lh3.googleusercontent.com/a-/AOh14GjUBcp8DPOAWXRaBbTUcnATNTIt5viK7R-wT-XI=s96-c"
                }
            },
            {
                "isLeft": false,
                "totalPayment": 0,
                "totalRemain": 0,
                "_id": "5e76fc6ff770e3334cb3b060",
                "user": {
                    "_id": "5e721ed04b4c1b00049b7ffd",
                    "username": "HungVP1",
                    "fullName": "Vu Phi Hung"
                }
            }
        ],
        "admin": {
            "_id": "5e6e2577b51d5900043b05d3",
            "fullName": "T. K.D",
            "picture": "https://lh3.googleusercontent.com/a-/AOh14GgdiPx9qke2bjKZLPrB_iATwilG3KQ8zLT5xSgivw=s96-c"
        },
        "createdBy": "5e6e2577b51d5900043b05d3",
        "created_at": "2020-03-22T05:11:12.651Z",
        "updated_at": "2020-03-22T05:49:35.874Z",
        "__v": 3
    }
}
```
# 4. Change Note's status: Complete / Re-open Note

- Path: https://moneyxiaolin.herokuapp.com/notes/changeStatus
- Method : **PUT**
- Header: 
+ **Content-type: application/json**
+ **Money-Xiaolin-Auth: token_here....**

** Status: COMPLETED / OPENING 
- Body: type json
id : note_id
```json
{
	"id": "5e76f370869afd24f4864528",
	"status": "COMPLETED"
}
```
- Data response
```json
{
    "note": {
        "transactions": [
            "5e76f72af770e3334cb3b04b",
            "5e76f784f770e3334cb3b04f",
            "5e76fbb4f770e3334cb3b059",
            "5e76fcf9f770e3334cb3b065",
            "5e76fe71754a4a1138e40550"
        ],
        "status": "COMPLETED",
        "totalCashIn": 0,
        "totalCashOut": 5400000,
        "remainAmount": 0,
        "_id": "5e76f370869afd24f4864528",
        "name": "Anh em cay chuoi update",
        "description": "Update, them thang ml Hung android",
        "members": [
            {
                "isLeft": false,
                "totalPayment": 1000000,
                "totalRemain": 4400000,
                "_id": "5e76fc6ff770e3334cb3b05d",
                "user": {
                    "_id": "5e6e2577b51d5900043b05d3",
                    "fullName": "T. K.D",
                    "picture": "https://lh3.googleusercontent.com/a-/AOh14GgdiPx9qke2bjKZLPrB_iATwilG3KQ8zLT5xSgivw=s96-c"
                }
            },
            {
                "isLeft": false,
                "totalPayment": 1800000,
                "totalRemain": -1800000,
                "_id": "5e76fc6ff770e3334cb3b05e",
                "user": {
                    "_id": "5e6e63d5b0cf180004c05d32",
                    "fullName": "Lnd",
                    "picture": "https://platform-lookaside.fbsbx.com/platform/profilepic/?asid=853979011682836&height=50&width=50&ext=1586884819&hash=AeS59M3DAi1wv9Sm"
                }
            },
            {
                "isLeft": false,
                "totalPayment": 1800000,
                "totalRemain": -1800000,
                "_id": "5e76fc6ff770e3334cb3b05f",
                "user": {
                    "_id": "5e6f25bdc7f09f00040e8558",
                    "fullName": "X T2 Fate",
                    "picture": "https://lh3.googleusercontent.com/a-/AOh14GjUBcp8DPOAWXRaBbTUcnATNTIt5viK7R-wT-XI=s96-c"
                }
            },
            {
                "isLeft": false,
                "totalPayment": 800000,
                "totalRemain": -800000,
                "_id": "5e76fc6ff770e3334cb3b060",
                "user": {
                    "_id": "5e721ed04b4c1b00049b7ffd",
                    "username": "HungVP1",
                    "fullName": "Vu Phi Hung"
                }
            }
        ],
        "admin": {
            "_id": "5e6e2577b51d5900043b05d3",
            "fullName": "T. K.D",
            "picture": "https://lh3.googleusercontent.com/a-/AOh14GgdiPx9qke2bjKZLPrB_iATwilG3KQ8zLT5xSgivw=s96-c"
        },
        "createdBy": "5e6e2577b51d5900043b05d3",
        "created_at": "2020-03-22T05:11:12.651Z",
        "updated_at": "2020-03-22T05:59:36.406Z",
        "__v": 5
    }
}
```
**with each member:**
- totalPayment: total payment in all transactions
- totalRemain: total remain amount: If it is negative, member have to pay more. If it is possitive, member will receive amount from others members who has negative amount.
