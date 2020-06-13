# 1. Add transaction
## 1.1. Transaction OUT

- Path: https://moneyxiaolin.herokuapp.com/trans/add
- Method : **POST**
- Header: 
* 1.  Content-type: application/json
* 1.  Money-Xiaolin-Auth: token_here....

- Body: type json
+ payments: this is list of ids member in Note

```json
{
	
	"data" : {
		"note": "5e7c1b9786e56f4ec1c20323",
		"type": "OUT",
		"title": "Matxa yoni",
		"description": "mat xa tai 285 CMT8",
		"value": 800000,
		"payer": "5e6b3e6383564121e7d8804b",
		"payments": [
				{
					"user": "5e6b45818be76e28651e7e6f",
					"amount": 200000
				},
				{
					"user": "5e6b4618746f5d28e8823253",
					"amount": 200000
				},
				{
					"user": "5e71f1c5ac866115f4544217",
					"amount": 200000
				},
				{
					"user": "5e6b3e6383564121e7d8804b",
					"amount": 200000
				}
				
			]
		
		
	}
}
```

- Response:
```json
{
    "trans": {
        "value": 15000000,
        "users": [
            {
                "_id": "5e6b45818be76e28651e7e6f",
                "fullName": "Lnd",
                "picture": "https://platform-lookaside.fbsbx.com/platform/profilepic/?asid=853979011682836&height=50&width=50&ext=1586680449&hash=AeTLoM3tlsK9NTyg"
            },
            {
                "_id": "5e6b4618746f5d28e8823253",
                "fullName": "T. K.D",
                "picture": "https://lh3.googleusercontent.com/a-/AOh14GgdiPx9qke2bjKZLPrB_iATwilG3KQ8zLT5xSgivw=s96-c"
            },
            {
                "_id": "5e71f1c5ac866115f4544217",
                "fullName": "Danh Danh"
            }
        ],
        "remainAmount": 10000000,
        "status": "CREATED",
        "deleted": false,
        "_id": "5eb12a209162bf07f2eb8816",
        "note": "5eb127fe8a07a405fb82b0f4",
        "type": "OUT",
        "title": "Làm từ thiện",
        "description": "Giúp đỡ những em gái co đơn zú to ",
        "createdBy": {
            "_id": "5e6b45818be76e28651e7e6f",
            "fullName": "Lnd",
            "picture": "https://platform-lookaside.fbsbx.com/platform/profilepic/?asid=853979011682836&height=50&width=50&ext=1586680449&hash=AeTLoM3tlsK9NTyg"
        },
        "payer": {
            "_id": "5e6b45818be76e28651e7e6f",
            "fullName": "Lnd",
            "picture": "https://platform-lookaside.fbsbx.com/platform/profilepic/?asid=853979011682836&height=50&width=50&ext=1586680449&hash=AeTLoM3tlsK9NTyg"
        },
        "created_at": "2020-05-05T08:56:00.109Z",
        "updated_at": "2020-05-05T08:56:00.109Z",
        "__v": 0
    },
    "userRemainAmount": 10000000,
    "userPaymentAmount": 5000000,
    "userPaidAmount": 15000000,
    "totalCashOut": 15000000
}
```



## 1.2. Transaction IN

# 2. Get transaction
## 2.1. By transaction ID
- Path: https://moneyxiaolin.herokuapp.com/trans/id/5e7ab3a349838a030a8750eb
- Method : **GET**
- Header: 
* 1.  Content-type: application/json
* 1.  Money-Xiaolin-Auth: token_here..
- Data response
```json
{
    "trans": {
        "status": "CREATED",
        "_id": "5e7c4f4ea22a4c02dcb8527c",
        "type": "OUT",
        "title": "Matxa yoni",
        "description": "mat xa tai 285 CMT8",
        "payer": {
            "_id": "5e6b3e6383564121e7d8804b",
            "username": "tkdanh1",
            "fullName": "Le danh"
        },
        "createdBy": {
            "_id": "5e6b3e6383564121e7d8804b",
            "username": "tkdanh1",
            "fullName": "Le danh"
        },
        "created_at": "2020-03-26T06:44:30.441Z",
        "updated_at": "2020-03-26T06:44:30.441Z"
    },
    "trackings": [
        {
            "payment": 200000,
            "remain": -200000,
            "deleted": false,
            "_id": "5e7c4f4ea22a4c02dcb8527d",
            "user": {
                "_id": "5e6b45818be76e28651e7e6f",
                "fullName": "Lnd",
                "picture": "https://platform-lookaside.fbsbx.com/platform/profilepic/?asid=853979011682836&height=50&width=50&ext=1586680449&hash=AeTLoM3tlsK9NTyg"
            },
            "note": "5e7c1b9786e56f4ec1c20323",
            "trans": "5e7c4f4ea22a4c02dcb8527c",
            "type": "DEBT",
            "__v": 0,
            "created_at": "2020-03-26T06:44:30.453Z",
            "updated_at": "2020-03-26T06:44:30.453Z"
        },
        {
            "payment": 200000,
            "remain": -200000,
            "deleted": false,
            "_id": "5e7c4f4ea22a4c02dcb8527e",
            "user": {
                "_id": "5e6b4618746f5d28e8823253",
                "fullName": "T. K.D",
                "picture": "https://lh3.googleusercontent.com/a-/AOh14GgdiPx9qke2bjKZLPrB_iATwilG3KQ8zLT5xSgivw=s96-c"
            },
            "note": "5e7c1b9786e56f4ec1c20323",
            "trans": "5e7c4f4ea22a4c02dcb8527c",
            "type": "DEBT",
            "__v": 0,
            "created_at": "2020-03-26T06:44:30.453Z",
            "updated_at": "2020-03-26T06:44:30.453Z"
        },
        {
            "payment": 200000,
            "remain": -200000,
            "deleted": false,
            "_id": "5e7c4f4ea22a4c02dcb8527f",
            "user": {
                "_id": "5e71f1c5ac866115f4544217",
                "username": "tkdanh2",
                "fullName": "Danh Danh"
            },
            "note": "5e7c1b9786e56f4ec1c20323",
            "trans": "5e7c4f4ea22a4c02dcb8527c",
            "type": "DEBT",
            "__v": 0,
            "created_at": "2020-03-26T06:44:30.453Z",
            "updated_at": "2020-03-26T06:44:30.453Z"
        },
        {
            "payment": 200000,
            "remain": 600000,
            "deleted": false,
            "_id": "5e7c4f4ea22a4c02dcb85280",
            "user": {
                "_id": "5e6b3e6383564121e7d8804b",
                "username": "tkdanh1",
                "fullName": "Le danh"
            },
            "note": "5e7c1b9786e56f4ec1c20323",
            "trans": "5e7c4f4ea22a4c02dcb8527c",
            "type": "CASHBACK",
            "__v": 0,
            "created_at": "2020-03-26T06:44:30.453Z",
            "updated_at": "2020-03-26T06:44:30.453Z"
        }
    ]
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
            "value": 1800000,
            "users": [
                {
                    "_id": "5e6b45818be76e28651e7e6f",
                    "fullName": "Lnd",
                    "picture": "https://platform-lookaside.fbsbx.com/platform/profilepic/?asid=853979011682836&height=50&width=50&ext=1586680449&hash=AeTLoM3tlsK9NTyg"
                },
                {
                    "_id": "5e6b4618746f5d28e8823253",
                    "fullName": "T. K.D",
                    "picture": "https://lh3.googleusercontent.com/a-/AOh14GgdiPx9qke2bjKZLPrB_iATwilG3KQ8zLT5xSgivw=s96-c"
                },
                {
                    "_id": "5e71f1c5ac866115f4544217",
                    "username": "tkdanh2",
                    "fullName": "Danh Danh"
                },
                {
                    "_id": "5e6b3e6383564121e7d8804b",
                    "username": "tkdanh1",
                    "fullName": "Le danh"
                }
            ],
            "remainAmount": 1800000,
            "status": "CREATED",
            "deleted": false,
            "_id": "5e7db5ba17f240071668b771",
            "note": "5e7c1b9786e56f4ec1c20323",
            "type": "OUT",
            "title": "Matxa King",
            "description": "Tao deo choi nhung phai tra tien - tai Thuan Kieu, Can Tho",
            "payer": {
                "_id": "5e6b3e6383564121e7d8804b",
                "username": "tkdanh1",
                "fullName": "Le danh"
            },
            "createdBy": {
                "_id": "5e6b3e6383564121e7d8804b",
                "username": "tkdanh1",
                "fullName": "Le danh"
            },
            "created_at": "2020-03-27T08:13:46.793Z",
            "updated_at": "2020-03-27T08:13:46.793Z",
            "__v": 0
        },
        {
            "value": 2000000,
            "users": [
                {
                    "_id": "5e6b45818be76e28651e7e6f",
                    "fullName": "Lnd",
                    "picture": "https://platform-lookaside.fbsbx.com/platform/profilepic/?asid=853979011682836&height=50&width=50&ext=1586680449&hash=AeTLoM3tlsK9NTyg"
                },
                {
                    "_id": "5e6b4618746f5d28e8823253",
                    "fullName": "T. K.D",
                    "picture": "https://lh3.googleusercontent.com/a-/AOh14GgdiPx9qke2bjKZLPrB_iATwilG3KQ8zLT5xSgivw=s96-c"
                },
                {
                    "_id": "5e71f1c5ac866115f4544217",
                    "username": "tkdanh2",
                    "fullName": "Danh Danh"
                },
                {
                    "_id": "5e6b3e6383564121e7d8804b",
                    "username": "tkdanh1",
                    "fullName": "Le danh"
                }
            ],
            "remainAmount": 1500000,
            "status": "CREATED",
            "deleted": false,
            "_id": "5e7db61f17f240071668b776",
            "note": "5e7c1b9786e56f4ec1c20323",
            "type": "OUT",
            "title": "An nhau",
            "description": "Nhau ae xl",
            "payer": {
                "_id": "5e6b3e6383564121e7d8804b",
                "username": "tkdanh1",
                "fullName": "Le danh"
            },
            "createdBy": {
                "_id": "5e6b3e6383564121e7d8804b",
                "username": "tkdanh1",
                "fullName": "Le danh"
            },
            "created_at": "2020-03-27T08:15:27.439Z",
            "updated_at": "2020-03-27T08:15:27.439Z",
            "__v": 0
        }
    ],
    "userRemainAmount": 3300000,// tiền thừa/ thiếu
    "userPaymentAmount": 500000, // tiền đã chi tiêu của user
    "userPaidAmount": 3800000, // số tiền user đã bỏ ra 
    "totalPayment": 3800000 // tổng chi tiêu của sổ (tất cả user)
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
		"_id": "5e7e06afb6032f05d48b09b2",
		"note": "5e7cc2722f0fc8392051e757",
		"type": "OUT",
		"title": "Update Cafe vong sung suong con ciu",
		"description": "team building 3rd",
		"value": 1500000,
		"payer": "5e6e2577b51d5900043b05d3",
		"payments": [
				{
					"user": "5e721ed04b4c1b00049b7ffd",
					"amount": 500000
				},
				{
					"user": "5e6e63d5b0cf180004c05d32",
					"amount": 500000
				},
				{
					"user": "5e6f25bdc7f09f00040e8558",
					"amount": 0 // Nếu user bị xóa khỏi giao dịch cũ thì vẫn giữ trog list và set amount = 0
				}
				
			]
		
	}
}
```
Data response

```json
{
    "trans": {
        "value": 17000000,
        "users": [
            {
                "_id": "5e6b45818be76e28651e7e6f",
                "fullName": "Lnd",
                "picture": "https://platform-lookaside.fbsbx.com/platform/profilepic/?asid=853979011682836&height=50&width=50&ext=1586680449&hash=AeTLoM3tlsK9NTyg"
            },
            {
                "_id": "5e6b4618746f5d28e8823253",
                "fullName": "T. K.D",
                "picture": "https://lh3.googleusercontent.com/a-/AOh14GgdiPx9qke2bjKZLPrB_iATwilG3KQ8zLT5xSgivw=s96-c"
            },
            {
                "_id": "5e71f1c5ac866115f4544217",
                "fullName": "Danh Danh"
            }
        ],
        "remainAmount": 0,
        "status": "CREATED",
        "deleted": false,
        "_id": "5eb272ce9b626d02769a59bd",
        "note": "5eb272c29b626d02769a59b6",
        "type": "OUT",
        "title": "Làm từ thiện",
        "description": "Giúp đỡ những em gái co đơn zú to ",
        "createdBy": {
            "_id": "5e6b45818be76e28651e7e6f",
            "fullName": "Lnd",
            "picture": "https://platform-lookaside.fbsbx.com/platform/profilepic/?asid=853979011682836&height=50&width=50&ext=1586680449&hash=AeTLoM3tlsK9NTyg"
        },
        "payer": {
            "_id": "5e6b45818be76e28651e7e6f",
            "fullName": "Lnd",
            "picture": "https://platform-lookaside.fbsbx.com/platform/profilepic/?asid=853979011682836&height=50&width=50&ext=1586680449&hash=AeTLoM3tlsK9NTyg"
        },
        "created_at": "2020-05-06T08:18:22.041Z",
        "updated_at": "2020-05-06T08:20:16.897Z",
        "__v": 0
    },
    "userRemainAmount": 10000000,
    "userPaymentAmount": 7000000,
    "userPaidAmount": 17000000,
    "totalCashOut": 17000000
}
```
# 4. Delete transaction:
- Path: https://moneyxiaolin.herokuapp.com/trans/delete/5e9f25f09e243f62d7c0f9df
- Request param: transId
- Required Authentication token
- Method: DELETE
- Data response:
```json
{
    "trans": {
        "_id": "5e9f25f09e243f62d7c0f9df",
        "deleted": true,
        "note": "5e9f25d89e243f62d7c0f9d8"
    },
    "userRemainAmount": 0,
    "userPaymentAmount": 0,
    "userPaidAmount": 0
}
```

# 5. Un-Delete transaction:
- Path: https://moneyxiaolin.herokuapp.com/trans/undelete/5e9f25f09e243f62d7c0f9df
- Request param: transId
- Required Authentication token
- Method: PUT
- Data response:
```json
{
    "trans": {
        "_id": "5e9f25f09e243f62d7c0f9df",
        "deleted": false,
        "note": "5e9f25d89e243f62d7c0f9d8"
    },
    "userRemainAmount": 0,
    "userPaymentAmount": 0,
    "userPaidAmount": 0
}
```


