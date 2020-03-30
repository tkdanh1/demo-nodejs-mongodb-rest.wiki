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
    	"birthday": "13/06/1994",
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
    "status": "ok",
    "data": {
        "_id": "5e6e29d7b205fa1ae46f09f0",
        "username": "ahihi01",
        "fullName": "Danh Danh Le",
        "passwordHash": "$2a$08$SmhBtll4Y37bByaKc3Js4uq.3p1PNN.eRqT38sDmlVQe7rve1r9H6",
        "type": "NORMAL",
        "tokens": [
            {
                "_id": "5e6e29d8b205fa1ae46f09f1",
                "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...."
            },
            {
                "_id": "5e6e2a73b205fa1ae46f09f2",
                "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...."
            },
            {
                "_id": "5e6e2c57b205fa1ae46f09f3",
                "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...."
            }
        ],
        "created_at": "2020-03-15T13:12:55.990Z",
        "updated_at": "2020-03-15T13:28:25.919Z",
        "__v": 3,
        "birthday": "13/06/1994",
        "email": "tdanh1@gmail.com",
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
    "user": {
        "_id": "5e6e2577b51d5900043b05d3",
        "type": "GOOGLE",
        "fullName": "T. K.D",
        "email": "tkdanhpro@gmail.com",
        "googleId": "102806153551173991098",
        "picture": "https://lh3.googleusercontent.com/a-/AOh14GgdiPx9qke2bjKZLPrB_iATwilG3KQ8zLT5xSgivw=s96-c",
        "totalSpentAmount": 0,
        "totalLoanAmount": 0,
        "tokens": [
            {
                "_id": "5e6e2578b51d5900043b05d4",
                "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...."
            }
        ],
        "created_at": "2020-03-15T12:54:15.796Z",
        "updated_at": "2020-03-15T12:54:16.033Z",
        "__v": 1
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...."
}
// user "token": ""  this is access token and store at client devices
```


