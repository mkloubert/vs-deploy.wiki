[[Home]] >> [[Targets|Home#targets-]] >> dropbox

# DropBox folder

Uploads files to a DropBox folder.

```json
{
    "deploy": {
        "targets": [
            {
                "type": "dropbox",
                "name": "My DropBox folder",
                "description": "Deploy to my DropBox folder",

                "dir": "/sub/directory/inside/the/folder",
                "token": "<ACCESS-TOKEN>",
                "empty": true
            },    
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `dir` | The target directory inside the folder. Default: `/` |
| `empty` | Delete target directory be deploy or not. Default: `(false)` |
| `token` | The generated access token from [App Console](https://www.dropbox.com/developers/apps). |
