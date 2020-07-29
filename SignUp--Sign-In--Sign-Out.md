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
    "user": {
        "settings": {},
        "notes": [],
        "_id": "5f20ecbab978cc4f588816da",
        "type": "FACEBOOK",
        "fullName": "Lnd",
        "email": "tkdanh3@gmail.com",
        "picture": "https://platform-lookaside.fbsbx.com/platform/profilepic/?asid=853979011682836&height=50&width=50&ext=1598585273&hash=AeTDPBRbT4ekjcoE",
        "facebookId": "853979011682836",
        "facebookLink": "https://www.facebook.com/app_scoped_user_id/YXNpZADpBWEVuaktocTFQeGh4M3c5dFVTdzdneV9yMkdBb1VmTVNUdkkxVFQzWGxRMVhLZAVlMcXhhVXd4cDcySHN0cllucUVwWnd0eW0ySGtPMHZAhakY1SFZAVaTZAwUUhfVEY5M2xYVmQtVHVMQlVtV1RIOFVT/",
        "totalSpentAmount": 0,
        "totalLoanAmount": 0,
        "friends": [],
        "created_at": "2020-07-29T03:27:54.010Z",
        "updated_at": "2020-07-29T03:27:54.010Z",
        "__v": 0
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjVmMjBlY2JhYjk3OGNjNGY1ODg4MTZkYSIsImZhY2Vib29rSWQiOiI4NTM5NzkwMTE2ODI4MzYiLCJpYXQiOjE1OTU5OTMyNzR9.7ETRc8JYtGTYprDW_Io1NGZlra5ZBRWXYvWT9TjEqPE"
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
        "settings": {},
        "notes": [],
        "_id": "5f20ebf22f9fd34e48bf0473",
        "type": "GOOGLE",
        "fullName": "T. K.D",
        "email": "tkdanhpro@gmail.com",
        "googleId": "102806153551173991098",
        "picture": "https://lh3.googleusercontent.com/a-/AOh14GgdiPx9qke2bjKZLPrB_iATwilG3KQ8zLT5xSgivw=s96-c",
        "totalSpentAmount": 0,
        "totalLoanAmount": 0,
        "friends": [],
        "created_at": "2020-07-29T03:24:34.552Z",
        "updated_at": "2020-07-29T03:24:34.552Z",
        "__v": 0
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjVmMjBlYmYyMmY5ZmQzNGU0OGJmMDQ3MyIsImdvb2dsZUlkIjoiMTAyODA2MTUzNTUxMTczOTkxMDk4IiwiaWF0IjoxNTk1OTkzMDc0fQ.zWRlEmB36hSnj7CcQYy2DIA6AnIMc0D7Yhn40UpaKV0"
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
        "username": "tkdanh1",
        "fullName": "Ahihi1",
        "email": "tkdanh1@gmail.com",
        "type": "NORMAL",
        "notes": [],
        "contacts": [],
        "created_at": "2020-07-22T03:29:15.967Z",
        "updated_at": "2020-07-22T03:29:15.967Z",
        "deleted": false,
        "id": "b061f293-a435-413b-bcc5-54192e01e5f1"
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6ImIwNjFmMjkzLWE0MzUtNDEzYi1iY2M1LTU0MTkyZTAxZ....Y"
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
    "user": {
        "username": "tkdanh1",
        "contacts": [],
        "fullName": "Ahihi1",
        "updated_at": "2020-07-22T03:29:15.967Z",
        "id": "b061f293-a435-413b-bcc5-54192e01e5f1",
        "created_at": "2020-07-22T03:29:15.967Z",
        "email": "tkdanh1@gmail.com",
        "type": "NORMAL",
        "notes": [],
        "deleted": false
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6ImIwNjFmMjkzLWE0MzUtN..."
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
        "id": "5ebcc2e355f6ae4ac1d9342a",
        "type": "APPLE",
        "appleId": "apple_5eb7bc6908391615c54d636e",
        "fullName": "danh le",
        "email": "danhln@apple.com",
        "notes": [],
        "contacts": [],
        "created_at": "2020-05-14T04:02:43.802Z",
        "updated_at": "2020-05-14T04:09:52.228Z",
        "deleted": false

    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjVlYmNjMmUzNTVmNmFlNGFjMWQ5MzQyYSIsImlhdCI6MTU4OTQyOTM5Mn0.Wie0uMGDfBz80pYE-xsyfGbYeYyL4V3l3m9k6xOSYmY"
}
```