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
    "user": {
        "_id": "5e6b3e6383564121e7d8804b",
        "username": "tkdanh1",
        "fullName": "Le danh",
        "passwordHash": "$2a$08$xqjsEzytjb7jOhxY3lTHbuEGsxyHubmcDV6nhx5H0pvsIfc5ZOWmG",
        "type": "NORMAL",
        "tokens": [
            {
                "_id": "5e709721b65d0c67c667ee07",
                "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjVlNmIzZTYzODM1NjQxMjFlN2Q4ODA0YiIsInVzZXJuYW1lIjoidGtkYW5oMSIsInBhc3N3b3JkSGFzaCI6IiQyYSQwOCR4cWpzRXp5dGpiN2pPaHhZM2xUSGJ1RUdzeHlIdWJtY0RWNm5oeDVIMHB2c0lmYzVaT1dtRyIsImlhdCI6MTU4NDQzNzAyNX0.GXcJKrNiLQE2aJa02hqaDQfANnfIlSkTlkImq-IxII0"
            }
        ],
        "created_at": "2020-03-13T08:03:47.433Z",
        "updated_at": "2020-03-17T09:23:45.535Z",
        "__v": 14,
        "email": "danhln@gnt.com.vn"
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjVlNmIzZTYzODM1NjQxMjFlN2Q4ODA0YiIsInVzZXJuYW1lIjoidGtkYW5oMSIsInBhc3N3b3JkSGFzaCI6IiQyYSQwOCR4cWpzRXp5dGpiN2pPaHhZM2xUSGJ1RUdzeHlIdWJtY0RWNm5oeDVIMHB2c0lmYzVaT1dtRyIsImlhdCI6MTU4NDQzNzAyNX0.GXcJKrNiLQE2aJa02hqaDQfANnfIlSkTlkImq-IxII0"
}
```