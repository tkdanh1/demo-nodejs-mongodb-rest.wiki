## notification có type là 1 Enum String, có các giá trị như sau:
- "type": "INVITATION": cho noti liên quan đến lời mời vào sổ
- "type": "GENERAL": cho các noti chung (hiện chưa có noti loại này, đây là default value)
# 1.  Get by user
- Path: /notifications/me
- Method: GET
- Response:
```json
{
    "notifications": [
        {
            "status": "NEW",
            "type": "INVITATION",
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
            "type": "INVITATION",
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
    "notification": {
        "status": "SEEN",
        "type": "INVITATION",
        "deleted": false,
        "_id": "5f904f613bd85368cd34286d",
        "user": "5e9efe1cbc61981543cee369",
        "attachment": {
            "status": "ACCEPTED",
            "_id": "5f904ba583620965b1a24794",
            "note": "5f904ba583620965b1a24790",
            "receiver": "5e9efe05bc61981543cee365",
            "sender": "5e9efe1cbc61981543cee369",
            "created_at": "2020-10-21T14:54:29.274Z",
            "updated_at": "2020-10-21T14:54:29.274Z",
            "__v": 0
        },
        "created_at": "2020-10-21T15:10:25.763Z",
        "updated_at": "2020-10-21T15:18:46.237Z",
        "__v": 0
    }
}
```

# 3. Deleted by ID
- Path: /notifications/id/this_is_notification_id
- Method: DELETE

- Response:
```json
{
    "deleted": true
}
```

# 4. Mark all read
- Path: /notifications/mark-all-read
- Method: PUT

- Response:
```json
{
    "updated": true
}
```