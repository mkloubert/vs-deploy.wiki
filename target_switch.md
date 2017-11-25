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
