[[Home]] >> [[Settings|Home#settings--]] >> Commands

# Commands

Defines one or more commands that should be available in VS Code.

```json
{
    "deploy": {
        "commands": [
            {
                "command": "mkloubert.mycommand",

                "script": "./my-script.js",
                "options": {
                    "MK": 23979,
                    "TM": "5979"
                },

                "button": {
                    "text": "My command",
                    "tooltip": "An optional button for the command"
                }
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `button` | Settings for optional button in the status bar. |
| `options` | Optional data for the execution. |
| `script` | The path of the script that is executed when command is invoked. |

### button

| Name | Description |
| ---- | --------- |
| `color` | The custom (text) color for the button. Default `#ffffff` |
| `isRight` | Set button on the right side or not. Default `(false)` |
| `priority` | The custom priority. |
| `show` | Show button on startup or not. Default `(true)` |
| `text` | The caption for the button. |
| `isRight` | The tooltip for the button. |

## Example

```javascript
function execute(args) {
    return new Promise(function(resolve, reject) {
        try {
            // s. https://code.visualstudio.com/Docs/extensionAPI/vscode-api
            var vscode = args.require('vscode');

            vscode.window.showInformationMessage('Hello, TM: ' + args.options.TM);
            vscode.window.showInformationMessage('Hello, MK: ' + args.options.MK);

            resolve();
        }
        catch (e) {
            reject(e);
        }
    });
}
exports.execute = execute;
```

### args

s. [ScriptCommandExecutorArguments](https://mkloubert.github.io/vs-deploy/interfaces/_contracts_.scriptcommandexecutorarguments.html)
