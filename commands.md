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
| `command` | The ID of the command. |
| `options` | Optional data for the execution. |
| `script`<sup>*</sup> | The path of the script that is executed when command is invoked. |

<sup>* supports [[placeholders|values]]</sup>

### button

| Name | Description |
| ---- | --------- |
| `color`<sup>*</sup> | The custom (text) color for the button. Default `#ffffff` |
| `isRight` | Set button on the right side or not. Default `(false)` |
| `priority` | The custom priority. |
| `show` | Show button on startup or not. Default `(true)` |
| `text`<sup>*</sup> | The caption for the button. |
| `tooltip`<sup>*</sup> | The tooltip for the button. |

<sup>* supports [[placeholders|values]]</sup>

## Example

```javascript
exports.execute = function(args) {
    return new Promise(function(resolve, reject) {
        try {
            // s. https://code.visualstudio.com/Docs/extensionAPI/vscode-api
            var vscode = args.require('vscode');

            vscode.window.showInformationMessage('Hello, TM: ' + args.options.TM);
            vscode.window.showInformationMessage('Hello, MK: ' + args.options.MK);

            // this property can be used to store
            // data for this command only
            // 
            // this data will be available at the next execution(s)
            // while the current session
            args.commandState = 22121986;

            // this property can be used to store
            // data for this command and all the others commands
            // registrated by that extension
            // 
            // this data will be available at the next execution(s)
            // while the current session
            // 
            // HINT: the 'globalState' itself cannot be changed, but its properties!
            args.globalState.mycommand = 171081; 

            resolve(666);  // 666 is the optional
                           // result of the command
        }
        catch (e) {
            reject(e);
        }
    });

    // you also can return the result
    // directly instead of using a Promise
    // if your command runs SYNC
}
```

### args

s. [ScriptCommandExecutorArguments](https://mkloubert.github.io/vs-deploy/interfaces/_contracts_.scriptcommandexecutorarguments.html)
