There are 2 case when customer send a report:
1. If customer does not log in: param email is empty, empty=""
2. If customer logged in: use customer's email

* Path: https://moneyxiaolin.herokuapp.com/supports/add
* Method: POST
* Variables: 
```json
{
	
	"data" : {
		"email": "tkdanh1@gmail.com",
		"message": "App nhu con cec am dao hau mon! May thang loz!"
	}
}
```
*If success, return true
```json
{
    "success": true
}
```

*Email will send to inbox of admin inbox: 
moneyxiaolin@gmail.com
