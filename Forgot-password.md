
# 1. Input email address to get verify code:
**NOTE: VERIFY CODE has 6 digits**
* Path: https://moneyxiaolin.herokuapp.com/users/forgotPassword
* Method: POST
* Data body: 
```json
{
	
	"data" : {
		"email": "tkdanh1@gmail.com"
	}
}
```
* Response:
```json
{
    "code": 129911
}
```

# 2. Verify code:
* Verify code  will send to email, user check inbox mail to get verify code
* Path: https://moneyxiaolin.herokuapp.com/users/verifyForgotPasswordCode
* Method: POST
* Data body: 
```json
{
	
	"data" : {
		"code": 129911
	}
}
```
* Response: // true or false
```json
{
    "verified": true
}
```

If verify true => continue next step
# 3. Reset password
* Path: https://moneyxiaolin.herokuapp.com/users/resetPassword
* Method: POST
* Data body: 
```json
{
	
	"data" : {
		"code": 129911,
		"newPassword": "btx24680"
	}
}
```
* Response:
```json
{
    "user": {
        "notes": [],
        "_id": "5e71f1c5ac866115f4544217",
        "username": "tkdanh2",
        "passwordHash": "$2a$08$FAP58ag/4fqZelFckTqkHuqDRm59djJhtwHJ3IV8SbBwnqAsSz/mS",
        "fullName": "Danh Danh",
        "email": "tkdanh1@gmail.com",
        "type": "NORMAL",
        "totalSpentAmount": 0,
        "totalLoanAmount": 0,
        "tokens": [
            {
                "_id": "5e9d472f2a348a3064c3ea7c",
                "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjVlNzFmMWM1YWM4NjYxMTVmNDU0NDIxNyIsInVzZXJuYW1lIjoidGtkYW5oMiIsInBhc3N3b3JkSGFzaCI6IiQyYSQwOCRGQVA1OGFnLzRmcVplbEZja1Rxa0h1cURSbTU5ZGpKaHR3SEozSVY4U2JCd25xQXNTei9tUyIsImlhdCI6MTU4NzM2NTY3OX0.B6BqjfJ5gfS1g6Ptq4DGwltSNz4D_Y9_Ds4rtsRuo90"
            }
        ],
        "created_at": "2020-03-18T10:02:45.954Z",
        "updated_at": "2020-04-20T06:54:39.021Z",
        "__v": 4,
        "friends": []
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjVlNzFmMWM1YWM4NjYxMTVmNDU0NDIxNyIsInVzZXJuYW1lIjoidGtkYW5oMiIsInBhc3N3b3JkSGFzaCI6IiQyYSQwOCRGQVA1OGFnLzRmcVplbEZja1Rxa0h1cURSbTU5ZGpKaHR3SEozSVY4U2JCd25xQXNTei9tUyIsImlhdCI6MTU4NzM2NTY3OX0.B6BqjfJ5gfS1g6Ptq4DGwltSNz4D_Y9_Ds4rtsRuo90"
}
```
