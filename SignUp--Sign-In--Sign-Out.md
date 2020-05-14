# 1. Login with facebook:
- Path: 
https://moneyxiaolin.herokuapp.com/users/fb/verify_token
- Method : POST
- Header: 
  Content-type: application/json

- Body: type json

```json
{ "accessToken": "facebook token here" }
```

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


**// user "token": ""  this is access token and store at client devices**

# 2. Login with Google account
- Path: 
https://moneyxiaolin.herokuapp.com/users/gg/verify_token
- Method : POST
- Header: 
  Content-type: application/json

- Body: type json // this token is id_token from google service
```json
{ "accessToken" : "id_token from google here" }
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
# 3. Sign up with username password
REGEX:
```java
var usernameRegex = /^[a-zA-Z0-9]+$/
var passwordRegex = /^[a-zA-Z0-9]*\S{6,}$/
va fullNameRegex = /^[a-zA-Z0-9]+$/
```

*NOTE: Validation:
```
1. username: must be >= 6 characters
2. password: must be  >= 6 characters
3. fullName: must be  >=2 characters
```

- Path: 
https://moneyxiaolin.herokuapp.com/users/signUp
- Method: POST

- Header: 
  Content-type: application/json

- Body: type json 
```json
{
    "data": {
    	"username": "ahihi01",
    	"fullName": "Ahihi",
    	"email": "vantientu17030@gmail.com", // this field can be empty
        "passwordHash": "12345678"
    }
}
```

- Reponse:
```json
{

    "user": {
        "_id": "5e6e29d7b205fa1ae46f09f0",
        "username": "ahihi01",
        "fullName": "Tien",
        "passwordHash": "$2a$08$SmhBtll4Y37bByaKc3Js4uq.3p1PNN.eRqT38sDmlVQe7rve1r9H6",
        "type": "NORMAL",
        "tokens": [
            {
                "_id": "5e6e29d8b205fa1ae46f09f1",
                "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...."
            }
        ],
        "created_at": "2020-03-15T13:12:55.990Z",
        "updated_at": "2020-03-15T13:12:56.026Z",
        "__v": 1
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...."
}
```

# 4. Sign In with username password
- Path: 
https://moneyxiaolin.herokuapp.com/users/signIn
- Method : POST
- Header: 
  Content-type: application/json

- Body: type json 
```json
{
    "data": {
    	"username": "ahihi01",       
        "passwordHash": "12345678"
    }
}
```

- Reponse:
```json
{
    
    "newUser": {
        "_id": "5e6e29d7b205fa1ae46f09f0",
        "username": "ahihi01",
        "fullName": "Tien",
        "passwordHash": "$2a$08$SmhBtll4Y37bByaKc3Js4uq.3p1PNN.eRqT38sDmlVQe7rve1r9H6",
        "type": "NORMAL",
        "tokens": [
            {
                "_id": "5e6e29d8b205fa1ae46f09f1",
                "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...."
            }
        ],
        "created_at": "2020-03-15T13:12:55.990Z",
        "updated_at": "2020-03-15T13:12:56.026Z",
        "__v": 1
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...."
}
```

# 5. Login with apple id:
- Path: 
https://moneyxiaolin.herokuapp.com/users/apple/verify
- Method : POST
- Header: 
  Content-type: application/json

- Body: type json

```json
{
	
	"data" : {
		"userId": "apple_5eb7bc6908391615c54d636e",
		"fullName": "danh le",
		"email": "danhln@apple.com"
		
	}
}
``

- Data response
```json
{
    "user": {
        "notes": [],
        "_id": "5ebcc2e355f6ae4ac1d9342a",
        "type": "APPLE",
        "appleId": "apple_5eb7bc6908391615c54d636e",
        "fullName": "danh le",
        "email": "danhln@apple.com",
        "tokens": [
            
            {
                "_id": "5ebcc4908568a468bec8075f",
                "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjVlYmNjMmUzNTVmNmFlNGFjMWQ5MzQyYSIsImlhdCI6MTU4OTQyOTM5Mn0.Wie0uMGDfBz80pYE-xsyfGbYeYyL4V3l3m9k6xOSYmY"
            }
        ],
        "friends": [],
        "created_at": "2020-05-14T04:02:43.802Z",
        "updated_at": "2020-05-14T04:09:52.228Z",
        "__v": 5
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjVlYmNjMmUzNTVmNmFlNGFjMWQ5MzQyYSIsImlhdCI6MTU4OTQyOTM5Mn0.Wie0uMGDfBz80pYE-xsyfGbYeYyL4V3l3m9k6xOSYmY"
}
```