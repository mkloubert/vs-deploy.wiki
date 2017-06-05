[[Home]] >> [[Targets|Home#targets-]] >> prompt

# Prompt

Asks the user for a list of settings that will be applied to one or more other targets.

```json
{
    "deploy": {
        "targets": [
            {
                "type": "prompt",
                "name": "FTP server",

                "prompts": [
                    {
                        "text": "Please enter your username",

                        "properties": [ "user" ],
                        "defaultValue": "/my_package_files",

                        "cache": true,
                        "showAlways": true
                    },
                    
                    {
                        "valuePlaceHolder": "Please enter the password for '${user}'",
                        
                        "isPassword": true,
                        "properties": [ "password" ],
                        
                        "cache": true
                    }
                ],
                
                "targets": [ "FTP server template" ]
            },
            
            {
                "name": "FTP server template",
                "type": "ftp",
                
                "isHidden": true,

                "user": "<NO NEED TO SET: This is done by 1st prompt of 'FTP server' target>",
                "password": "<NO NEED TO SET: This is done by 2nd prompt of 'FTP server' target>"
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `prompts` | One or more [prompt entry](). |
| `targets` | One or more target name to deploy to. |

## Prompts
