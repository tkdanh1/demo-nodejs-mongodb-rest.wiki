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
    "status": "ok",
    "data": {
        "notes": [],
        "_id": "5e6b3e6383564121e7d8804b",
        "username": "tkdanh1",
        "fullName": "Danh 20cm",
        "passwordHash": "$2a$08$xqjsEzytjb7jOhxY3lTHbuEGsxyHubmcDV6nhx5H0pvsIfc5ZOWmG",
        "type": "NORMAL",
        "tokens": [
            {
                "_id": "5e709721b65d0c67c667ee07",
                "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjVlNmIzZTYzODM1NjQxMjFlN2Q4ODA0YiIsInVzZXJuYW1lIjoidGtkYW5oMSIsInBhc3N3b3JkSGFzaCI6IiQyYSQwOCR4cWpzRXp5dGpiN2pPaHhZM2xUSGJ1RUdzeHlIdWJtY0RWNm5oeDVIMHB2c0lmYzVaT1dtRyIsImlhdCI6MTU4NDQzNzAyNX0.GXcJKrNiLQE2aJa02hqaDQfANnfIlSkTlkImq-IxII0"
            }
        ],
        "created_at": "2020-03-13T08:03:47.433Z",
        "updated_at": "2020-03-30T06:07:52.935Z",
        "__v": 14,
        "email": "danhln@gnt.com.vn",
        "birthday": "1994-06-12T17:00:00.000Z",
        "friends": []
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


