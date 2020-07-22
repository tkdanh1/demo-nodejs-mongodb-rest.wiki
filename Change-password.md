1. - Path: 
https://moneyxiaolin.herokuapp.com/users/changePassword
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
		"oldPassword": "12345679",
		"newPassword": "123456789"
		
	}
}
```

- Response:
```json
{
    "status": "success",
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjU2ZD..."
}
```