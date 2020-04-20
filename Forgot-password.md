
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
    "verified": true
}
```

* If verified = true, check inbox mail to get new password.
* New password is a String number with 8 digits

