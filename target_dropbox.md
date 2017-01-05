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
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `dir` | The target directory inside the folder. Default: `/` |
| `empty` | Delete target directory before deploy or not. Default: `(false)`. **HINT:** Empty the root directory is currently NOT supported!  |
| `token` | The generated access token from [App Console](https://www.dropbox.com/developers/apps). |
| `transformer` | The optional path to the script that transforms the data of a file BEFORE it is send. s. [[Transform data|transform_data]] |
| `transformerOptions` | The data for the "file data transformation", if needed. |
