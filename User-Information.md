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
        "deleted": false,
        "username": "tkdanh1",
        "phoneNumber": "0963231125",
        "contacts": [],
        "gender": "MALE",
        "picture": "https://linkconheo.com",
        "fullName": "Danh",
        "updated_at": "2020-07-22T03:45:41.165Z",
        "id": "56d90765-c25f-492b-9db4-3bd877105764",
        "created_at": "2020-07-22T03:40:37.014Z",
        "birthday": "1994/06/06",
        "email": "tdanh1@gmail.com",
        "type": "NORMAL",
        "notes": []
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
    "user": {
        "deleted": false,
        "username": "tkdanh1",
        "phoneNumber": "0963231125",
        "contacts": [],
        "gender": "MALE",
        "picture": "https://linkconheo.com",
        "fullName": "Danh",
        "updated_at": "2020-07-22T03:58:49.401Z",
        "id": "56d90765-c25f-492b-9db4-3bd877105764",
        "created_at": "2020-07-22T03:40:37.014Z",
        "birthday": "1994/06/06",
        "email": "tdanh1@gmail.com",
        "type": "NORMAL",
        "notes": []
    }
}

```


