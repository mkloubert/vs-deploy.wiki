[[Home]] >> [[Targets|Home#targets-]] >> switch

# [!!!IN DEVELOPMENT!!!] Switch

Switches between existing targets.

```json
{
    "deploy": {
        // ...

        "targets": [
            {
                "name": "My SFTP switch",
                "type": "switch",

                "options": [
                    {
                        "name": "Server 1",
                        "targets": [ "sftp1" ],

                        "isDefault": true
                    },

                    {
                        "name": "Server 2",
                        "targets": [ "sftp2" ]
                    }
                ]
            },

            {
                "name": "sftp1",
                "type": "sftp",
                
                // ...
            },
            {
                "name": "sftp2",
                "type": "sftp",
                
                // ...
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `options` | One or more [option](#options). Can also be one or more string which the [targets](homei#targets-) to deploy to. |

## Options


