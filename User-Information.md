# 1. Edit user information

- Path: 
https://moneyxiaolin.herokuapp.com/users/update
- Method: **PUT**
- Header: 
```
  Content-type: application/json
 Money-Xiaolin-Auth: "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
```
- Body: type json 
```json
{
    "data": {
    	"fullName": "Danh Danh Le",
    	"birthday": "yyyy/mm/dd",
    	"gender": "MALE",
    	"email": "tdanh1@gmail.com",
    	"phoneNumber": "0963231125",
        "picture": "https://linkconheo.com"
    }
}
```

- Response:
```json
{
    "user": {
        "settings": {},
        "notes": [],
        "_id": "5f20e452475c3b3135fc2a93",
        "username": "tkdanh1",
        "fullName": "Danh Danh Le",
        "email": "tkdanh1@gmail.com",
        "type": "NORMAL",
        "picture": "https://linkconheo.com",
        "totalSpentAmount": 0,
        "totalLoanAmount": 0,
        "friends": [],
        "created_at": "2020-07-29T02:52:02.720Z",
        "updated_at": "2020-07-29T03:07:55.957Z",
        "__v": 0,
        "birthday": "1994-06-12T17:00:00.000Z",
        "gender": "MALE",
        "phoneNumber": "0963231125"
    }
}
```

# 2. Get user information
- Path: 
https://moneyxiaolin.herokuapp.com/users/me
- Method : **GET**
- Header: 
```
  Content-type: application/json
Money-Xiaolin-Auth:  "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9....."
```

- Response:
```json
{
    "settings": {},
    "notes": [],
    "_id": "5f20e452475c3b3135fc2a93",
    "username": "tkdanh1",
    "fullName": "Danh Danh Le",
    "email": "tkdanh1@gmail.com",
    "type": "NORMAL",
    "picture": "https://linkconheo.com",
    "totalSpentAmount": 0,
    "totalLoanAmount": 0,
    "friends": [],
    "created_at": "2020-07-29T02:52:02.720Z",
    "updated_at": "2020-07-29T03:09:45.871Z",
    "__v": 0,
    "birthday": "1994-06-12T17:00:00.000Z",
    "gender": "MALE",
    "phoneNumber": "0963231125"
}

```


