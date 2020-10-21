# 1.  Get by user
- Path: /notifications/me
- Method: GET
- Response:
```json
{
    "notifications": [
        {
            "status": "NEW",
            "_id": "5f904f613bd85368cd34286d",
            "attachment": {
                "status": "ACCEPTED",
                "_id": "5f904ba583620965b1a24794",
                "note": "5f904ba583620965b1a24790",
                "receiver": "5e9efe05bc61981543cee365",
                "sender": "5e9efe1cbc61981543cee369",
                "created_at": "2020-10-21T14:54:29.274Z",
                "updated_at": "2020-10-21T14:54:29.274Z",
                "__v": 0
            }
        },
        {
            "status": "NEW",
            "_id": "5f904f8d49fc3469308037de",
            "attachment": {
                "status": "ACCEPTED",
                "_id": "5f904ba583620965b1a24794",
                "note": "5f904ba583620965b1a24790",
                "receiver": "5e9efe05bc61981543cee365",
                "sender": "5e9efe1cbc61981543cee369",
                "created_at": "2020-10-21T14:54:29.274Z",
                "updated_at": "2020-10-21T15:10:25.768Z",
                "__v": 0
            }
        }
    ]
}
```
# 2. Update status
- Path: /notifications/update
- Method: PUT
- Request body:
```json
{
	"id": "5f904f613bd85368cd34286d",
	"status" : "SEEN"
}
```

- Response:
```json
{
    "notification": "5f904f613bd85368cd34286d",
    "status": "SEEN"
}
```