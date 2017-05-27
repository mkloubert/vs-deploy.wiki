[[Home]] >> [[Targets|Home#targets-]] >> app

# Apps / executables / scripts (bash, batch, e.g.)

Deploys to an app, like a script or executable, on the local machine.

```json
{
    "deploy": {
        "targets": [
            {
                "type": "app",
                "name": "My App",
                "description": "An app to call",

                "app": "E:/test/deploy.cmd",
                "arguments": ["a", "b", "c"]
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `app`<sup>*</sup> | The path to the app. |
| `arguments` | One or more arguments for the execution which are added BEFORE the list of files are submitted to the app. |
| `envVars` | An object that defines environment variables for the new process by properties. |
| `noPlaceholdersForTheseVars` | Defines a list of one or more environment variables that should NOT use [[placeholders|values]]. You also can define `(true)` to deactivate the feature for all variables. |
| `runInTerminal` | Run in integrated terminal or not. Default: `(false)` |
| `separator` | The separator for the file list. Default: ` ` |
| `submitFileList` | Indicates if file list should be submitted to the app as arguments or not. Default: `(true)` |
| `runInTerminal` | Run in integrated terminal or not. Default: `(false)` |
| `useEnvVarsOfWorkspace` | Also use environment variables of the process of current workspace or not.. Default: `(false)` |

<sup>* supports [[placeholders|values]]</sup>
