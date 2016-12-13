[[Home]] >> [[Targets|Home#targets-]] >> script

# External Node.js based scripts

Deploys via a JS script.

```json
{
    "deploy": {
        "targets": [
            {
                "type": "script",
                "name": "My script",
                "description": "A deploy script",

                "script": "E:/test/deploy.js",
                "options": {
                    "TM": 5979,
                    "MK": "23979"
                }
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `options` | Optional value for the execution. |
| `script` | The script file to exeute. Default: `./deploy.js` |

## Implement own scripts

A script file has the following skeleton:

```javascript
// this function is REQUIRED
function deployFile(args) {
    return new Promise(function(resolve, reject) {
        try {
            //TODO

            resolve();
        }
        catch (e) {
            reject(e);
        }
    });
}
exports.deployFile = deployFile;

// this function is OPTIONAL
//
// by default the 'deployFile' is called for
// each file that s submitted that this function
function deployWorkspace(args) {
    return new Promise(function(resolve, reject) {
        try {
            //TODO

            resolve();
        }
        catch (e) {
            reject(e);
        }
    });
}
exports.deployWorkspace = deployWorkspace;
```

### args parameters

The `args` parameters have the following structure (for `DeployContext`, `DeployFileOptions` and `DeployWorkspaceOptions` interfaces see [contracts.ts](https://github.com/mkloubert/vs-deploy/blob/master/src/contracts.ts) file):

#### deployFile()

```typescript
/**
 * Arguments for deploying a file.
 */
interface DeployFileArguments {
    /**
     * The underlying deploy context.
     */
    context: DeployContext;
    /**
     * Deploy options.
     */
    deployOptions: DeployFileOptions;
    /**
     * The file to deploy.
     */
    file: string;
    /**
     * Options from the target configuration.
     */
    targetOptions: any;
}
```

#### deployWorkspace()

```typescript
/**
 * Arguments for deploying the workspace.
 */
interface DeployWorkspaceArguments {
    /**
     * The underlying deploy context.
     */
    context: DeployContext;
    /**
     * Deploy options.
     */
    deployOptions: DeployWorkspaceOptions;
    /**
     * The list of files to deploy.
     */
    files: string[];
    /**
     * Options from the target configuration.
     */
    targetOptions: any;
}
```

