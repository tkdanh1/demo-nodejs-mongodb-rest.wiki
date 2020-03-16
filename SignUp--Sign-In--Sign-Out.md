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
}```

// user "token": ""  this is access token and store at client devices

