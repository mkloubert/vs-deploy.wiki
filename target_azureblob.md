[[Home]] >> [[Targets|Home#targets-]] >> azureblob

# Azure blob storages

Deploys to a container of an Azure blob storage.

```json
{
    "deploy": {
        "targets": [
            {
                "type": "azureblob",
                "name": "My Azure blob storage",
                "description": "A container in an Azure blob storage",

                "container": "my-container",
                "account": "my-storage-account",
                "accessKey": "<ACCESS-KEY-FROM-AZURE-PORTAL>"
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `accessKey` | The access key from the [Azure portal](https://portal.azure.com). |
| `account` | The name of the storage account. |
| `checkBeforeDeploy` | Check for newer files before a deployment starts or not.  Default: `(false)` |
| `contentType` | Defines the content type for all files explicit. |
| `detectMime` | Detect MIME type or not. Default: `(true)` |
| `dir` | The directory inside the container where to deploy to. Default: `/` |
| `container` | The name of the container to deploy to. |
| `host` | The optional custom hostname to use. |
| `promptForKey` | Prompt for an access key if not defined. Default: `(true)` |
| `publicAccessLevel` | The public access level. Default: `blob`. See [How to use Blob storage from Node.js / Container security](https://docs.microsoft.com/en-us/azure/storage/storage-nodejs-how-to-use-blob-storage#create-a-container) for more information. |
| `transformer`<sup>*</sup> | The path to the script that [[transforms data\|transform_data]] before it is send / after it has been downloaded. |
| `transformerOptions` | Optional data for the transformer script. |

<sup>* supports [[placeholders|values]]</sup>
