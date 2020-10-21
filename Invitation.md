# 1. Get invitation list by user
- Method: GET
- Path: /invitations/me
- Response:

```json 
{
    "invitations": [
        {
            "status": "WAITING",
            "_id": "5f904ba583620965b1a24794",
            "note": {
                "_id": "5f904ba583620965b1a24790",
                "name": "Bia om"
            },
            "sender": {
                "_id": "5e9efe1cbc61981543cee369",
                "fullName": "Lnd",
                "picture": "https://platform-lookaside.fbsbx.com/platform/profilepic/?asid=853979011682836&height=50&width=50&ext=1590070044&hash=AeSiuY1dk16F5bCY"
            }
        }
    ]
}
```
# 2. Update status
- Method: PUT
- Path: /invitations/update
- Request body:
```json
{
	"id": "5f904ba583620965b1a24794",
	"status" : "ACCEPTED"
}
```
- Response:
```json
{
    "invitation": {
        "status": "ACCEPTED",
        "_id": "5f904ba583620965b1a24794",
        "note": {
            "_id": "5f904ba583620965b1a24790",
            "name": "Bia om"
        },
        "receiver": {
            "_id": "5e9efe05bc61981543cee365",
            "fullName": "danh 1"
        },
        "sender": {
            "_id": "5e9efe1cbc61981543cee369",
            "fullName": "Lnd",
            "picture": "https://platform-lookaside.fbsbx.com/platform/profilepic/?asid=853979011682836&height=50&width=50&ext=1590070044&hash=AeSiuY1dk16F5bCY"
        },
        "created_at": "2020-10-21T14:54:29.274Z",
        "updated_at": "2020-10-21T15:10:25.768Z",
        "__v": 0
    },
    "status": "ACCEPTED"
}
```