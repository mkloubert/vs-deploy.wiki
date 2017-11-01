[[Home]] >> [[Targets|Home#targets-]] >> dropbox

# DropBox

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
| `checkBeforeDeploy` | Check for newer files before a deployment starts or not.  Default: `(false)` |
| `dir` | The target directory inside the folder. Default: `/` |
| `empty` | Empty target directory BEFORE upload files or not. Default: `(false)` |
| `password` | An optional password to use for encrypting/decrypting files. |
| `passwordAlgorithm` | The algorithm for the password to use (s. [crypto.createCipher](https://nodejs.org/api/crypto.html#crypto_crypto_createcipher_algorithm_password)). Default: `aes-256-ctr` |
| `promptForToken` | Prompt for an access token if not defined. Default: `(true)` |
| `token` | The generated access token from [App Console](https://www.dropbox.com/developers/apps). |
| `transformer`<sup>*</sup> | The path to the script that [[transforms data\|transform_data]] before it is send / after it has been downloaded. |
| `transformerOptions` | Optional data for the transformer script. |

<sup>* supports [[placeholders|values]]</sup>
