# 1. Login with facebook:
- Path: 
https://moneyxiaolin.herokuapp.com/users/fb/verify_token
- Method : POST
- Header: 
  Content-type: application/json

- Body: type json

{ "accessToken": "facebook token here" }

- Response:
```json
{
   "user":{
      "_id":"5e6e2205b51d5900043b05d1",
      "type":"FACEBOOK",
      "fullName":"Lnd",
      "email":"",
      "picture":"https://platform-lookaside.fbsbx.com/platform/profilepic/?asid=853979011682836&height=50&width=50&ext=1586867971&hash=AeQBScFHN23hqp2M",
      "facebookId":"853979011682836",
      "facebookLink":"",
      "totalSpentAmount":0,
      "totalLoanAmount":0,
      "tokens":[
         {
            "_id":"5e6e2205b51d5900043b05d2",
            "token":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9....."
         }
      ],
      "created_at":"2020-03-15T12:39:33.549Z",
      "updated_at":"2020-03-15T12:39:33.792Z",
      "__v":1
   },
   "token":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9....."
}
```


// user "token": ""  this is access token and store at client devices

# 2. Login with Google account
- Path: 
https://moneyxiaolin.herokuapp.com/users/gg/verify_token
- Method : POST
- Header: 
  Content-type: application/json

- Body: type json // this token is id_token from google service

{ accessToken: "id_token from google here" }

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
                "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjVlNmUyNTc3YjUxZDU5MDAwNDNiMDVkMyIsImdvb2dsZUlkIjoiMTAyODA2MTUzNTUxMTczOTkxMDk4IiwiaWF0IjoxNTg0Mjc2ODU2fQ._qsshru1DUM4w9MKohTde54tTJmJX_KvqP8Hw9YUTDQ"
            }
        ],
        "created_at": "2020-03-15T12:54:15.796Z",
        "updated_at": "2020-03-15T12:54:16.033Z",
        "__v": 1
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjVlNmUyNTc3YjUxZDU5MDAwNDNiMDVkMyIsImdvb2dsZUlkIjoiMTAyODA2MTUzNTUxMTczOTkxMDk4IiwiaWF0IjoxNTg0Mjc2ODU2fQ._qsshru1DUM4w9MKohTde54tTJmJX_KvqP8Hw9YUTDQ"
}

// user "token": ""  this is access token and store at client devices
```

