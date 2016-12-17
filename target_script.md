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
        // tell extension that whole operation
        // has been completed
        var onCompleted = function(err, canceled) {
            args.canceled = canceled;

            if (err) {
                reject(err);
            }
            else {
                resolve(args);  // send input arguments
                                // back to the extension
            }
        };

        if (args.context.isCancelling()) {
            onCompleted(null, true);  // cancellation request
            return;
        }

        // use this to tell the extension that
        // we begin to deploy the file
        var onBeforeDeploy = function() {
            if (args.deployOptions.onBeforeDeploy) {
                args.deployOptions.onBeforeDeploy(args.sender, {
                    file: args.file,
                    target: args.target
                });
            }
        };

        try {
            onBeforeDeploy();

            //TODO: do the MAGIC here
            var helpers = args.context.require('./helpers');
            console.log('Helpers: ' + helpers.toStringSafe(12));

            onCompleted();
        }
        catch (e) {
            onCompleted(e);
        }
    });
}
exports.deployFile = deployFile;

// this function is OPTIONAL
//
// by default the 'deployFile' is called for
// each file that is submitted to this function
function deployWorkspace(args) {
    return new Promise(function(resolve, reject) {
        // tell extension that whole operation
        // has been completed
        var onCompleted = function(err, canceled) {
            args.canceled = canceled;

            if (err) {
                reject(err);
            }
            else {
                resolve(args);  // send input arguments
                                // back to the extension
            }
        };

        // use this to tell the extension that
        // we begin to deploy a file
        // from the 
        var onBeforeDeployFile = function(fileToDeploy) {
            if (args.deployOptions.onBeforeDeployFile) {
                args.deployOptions.onBeforeDeployFile(args.sender, {
                    file: fileToDeploy,
                    target: args.target
                });
            }
        };

        // tell extension that a file operation
        // has been completed
        var onFileCompleted = function(deployedFile, err) {
            if (args.deployOptions.onFileCompleted) {
                args.deployOptions.onFileCompleted(args.sender, {
                    error: err,
                    file: deployedFile,
                    target: args.target
                });
            }
        };

        try {
            // iterate over the file list
            // of 'args.files' property...
            for (var i = 0; i < args.files.length; i++) {
                if (args.context.isCancelling()) {
                    onCompleted(null, true);  // cancellation request
                    return;
                }

                var fileToDeploy = args.files[i];

                try {
                    onBeforeDeployFile(fileToDeploy);

                    //TODO: do the MAGIC here

                    onFileCompleted(fileToDeploy);
                }
                catch (e) {
                    onFileCompleted(fileToDeploy, e);
                }
            }

            onCompleted();
        }
        catch (e) {
            onCompleted(e);
        }
    });
}
exports.deployWorkspace = deployWorkspace;
```

### args parameters

The `args` parameters have the following structure (for `DeployContext`, `DeployFileOptions` and `DeployWorkspaceOptions` interfaces see [contracts.ts](https://github.com/mkloubert/vs-deploy/blob/master/src/contracts.ts); for `DeployTargetScript` see [script.ts](https://github.com/mkloubert/vs-deploy/blob/master/src/plugins/script.ts)):

#### deployFile()

```typescript
/**
 * Arguments for deploying a file.
 */
interface DeployFileArguments {
    /**
     * The script can indicate if operation has been canceled or not.
     */
    canceled?: boolean;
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
     * The underlying "parent" object.
     */
    sender: any;
    /**
     * The target.
     */
    target: DeployTargetScript;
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
     * The script can indicate if operation has been canceled or not.
     */
    canceled?: boolean;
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
     * The underlying "parent" object.
     */
    sender: any;
    /**
     * The target.
     */
    target: DeployTargetScript;
    /**
     * Options from the target configuration.
     */
    targetOptions: any;
}
```

