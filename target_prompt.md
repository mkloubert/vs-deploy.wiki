[[Home]] >> [[Targets|Home#targets-]] >> prompt

# Prompt

Asks the user for a list of settings that will be applied to one or more other targets.

The following example asks the user for an username and password and writes these values to `user` and `password` settings of `FTP server template` target.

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
| `prompts` | One or more [prompt entry](#prompts). |
| `targets` | One or more target name to deploy to. |

## Prompts

| Name | Description |
| ---- | --------- |
| `cache` | Save value in cache or not. Default: `(false)` |
| `defaultValue` | The initial value. |
| `description` | A description for the entry. |
| `ignoreFocusOut` | Set to `(true)` to keep the input box open when focus moves to another part of the editor or to another window. Default: `(true)` |
| `isPassword` | Input value is secret / a password. Default: `(false)` |
| `properties` | A list of one or more property names inside the target where to write the value to. |
| `showAlways` | Always show input box even if cached. Default: `(false)` |
| `text` | The text for the input box. |
| `type` | The value type. Default: `string` |
| `validator` | The path to a script that validates an user input. |
| `validatorOptions` | The options for the validator script. |
| `valuePlaceHolder` | The placeholder for the input box. |
