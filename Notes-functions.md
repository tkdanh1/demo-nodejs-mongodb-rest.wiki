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
	"data" : {
		"name": "Anh em cay me",
		"description": "text cc",
		"members": ["5e71f1c5ac866115f4544217", "5e6b45818be76e28651e7e6f"]
	}
}
```

- Response:
```json
{
    "note": {
        "transactions": [],
        "members": [
            "5e71f1c5ac866115f4544217",
            "5e6b45818be76e28651e7e6f"
        ],
        "_id": "5e71f1d6ac866115f4544219",
        "name": "Anh em cay me",
        "description": "text cc",
        "createdBy": "5e6b3e6383564121e7d8804b",
        "admin": "5e6b3e6383564121e7d8804b",
        "status": "OPENING",
        "totalAmount": 0,
        "remainAmount": 0,
        "created_at": "2020-03-18T10:03:02.584Z",
        "updated_at": "2020-03-18T10:03:02.584Z",
        "__v": 0
    }
}
```
# 2. Get Notes

## 2.1. By user logging in
- Path: https://moneyxiaolin.herokuapp.com/notes/me

## 2.2. By ID note
- Path: https://moneyxiaolin.herokuapp.com/notes/id/5e72503621a2400e94564d1e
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
            "members": [
                {
                    "username": "tkdanh1",
                    "fullName": "Le danh"
                }
            ],
            "totalAmount": 0,
            "remainAmount": 0,
            "_id": "5e71e0507c4f327eb7f899cf",
            "name": "Anh em cay khe",
            "description": "text cc",
            "createdBy": {
                "username": "tkdanh1",
                "fullName": "Le danh"
            },
            "admin": {
                "username": "tkdanh1",
                "fullName": "Le danh"
            },
            "status": "OPENING",
            "created_at": "2020-03-18T08:48:16.398Z",
            "updated_at": "2020-03-19T03:41:28.694Z",
            "__v": 0
        },
        {
            "transactions": [],
            "members": [
                {
                    "username": "tkdanh1",
                    "fullName": "Le danh"
                }
            ],
            "totalAmount": 0,
            "remainAmount": 0,
            "_id": "5e71e357fd95f9026ff48a35",
            "name": "Anh em cay chuoi",
            "description": "text cc",
            "createdBy": {
                "username": "tkdanh1",
                "fullName": "Le danh"
            },
            "admin": {
                "username": "tkdanh1",
                "fullName": "Le danh"
            },
            "status": "OPENING",
            "created_at": "2020-03-18T09:01:11.868Z",
            "updated_at": "2020-03-18T09:01:11.868Z",
            "__v": 0
        }
    ]
}
```
# 3. Update Note
- Path: 
https://moneyxiaolin.herokuapp.com/notes/update
- Method : **PUT**
- Header: 
+ **Content-type: application/json**
+ **Money-Xiaolin-Auth: token_here....**

- Body: type json

```json
{
	"id": "5e71e357fd95f9026ff48a35",
	"data" : {
		"name": "Anh em cay chuoi update",
		"description": "update text cc",
		"members": [
				"5e71f1c5ac866115f4544217", "5e6b45818be76e28651e7e6f"
			],
		"status": "LOCKED",
                "admin": "id of user admin" // this is optional, only use when needing to change note's admin
	}
}
```

- Response:
```json
{
    "note": {
        "transactions": [],
        "members": [
            "5e71f1c5ac866115f4544217",
            "5e6b45818be76e28651e7e6f"
        ],
        "totalAmount": 0,
        "remainAmount": 0,
        "_id": "5e71e357fd95f9026ff48a35",
        "name": "Anh em cay chuoi update",
        "description": "update text cc",
        "createdBy": "5e6b3e6383564121e7d8804b",
        "admin": "5e6b3e6383564121e7d8804b",
        "status": "LOCKED",
        "created_at": "2020-03-18T09:01:11.868Z",
        "updated_at": "2020-03-19T04:41:46.095Z",
        "__v": 0
    }
}
```
# 4. Finish Note