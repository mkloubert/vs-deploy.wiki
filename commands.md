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

Example for `my-script.js`:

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

## args

s. [ScriptCommandExecutorArguments](https://mkloubert.github.io/vs-deploy/interfaces/_contracts_.scriptcommandexecutorarguments.html)
