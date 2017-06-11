[[Home]] >> [[Packages|Home#packages-]] >> Sync when open

# Sync when open

This feature synchronizes files from a remote [target](https://github.com/mkloubert/vs-deploy/wiki#targets-) when opening in the editor automatically.

![Demo sync when open](https://raw.githubusercontent.com/mkloubert/vs-deploy/master/img/demo10.gif)

This happens:

* when the file exists on the remote side
* the remote file is newer
* the local file has NOT been changed while the current editor session (or `alwaysSyncIfNewer` is set to `(true)`)
* the target supports downloads

## Settings

### As object

```json
{
    "deploy": {
        "packages": [
            {
                "name": "My project",
                
                "syncWhenOpen": {
                    "files": [
                        "/**/*.php"
                    ],

                    "target": "My test target"
                }
            }
        ],

        "targets": [        
            {
                "name": "My test target",
                "type": "test"
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `exclude` | Files to exclude (s. [node-glob](https://github.com/isaacs/node-glob)). |
| `files` | Files to include (s. [node-glob](https://github.com/isaacs/node-glob)). Default: `**` |
| `target` | The name of the [target](https://github.com/mkloubert/vs-deploy/wiki#targets-) from where to sync. If not defined, the targets of the underlying [package](https://github.com/mkloubert/vs-deploy/wiki#packages-) are used. |
| `useGitIgnoreStylePatterns` | Also check directory patterns, like in `.gitignore` files, in that package or not. Default: `(true)` |

### As string (target name)

You can define the name of the [target](https://github.com/mkloubert/vs-deploy/wiki#targets-), that is used to sync files from.

In that case the [patterns](https://github.com/isaacs/node-glob) of the underlying [package](https://github.com/mkloubert/vs-deploy/wiki#packages-) are used.

```json
{
    "deploy": {
        "packages": [
            {
                "name": "My project",

                "files": [
                    "/**/*.php"
                ],

                "syncWhenOpen": "My test target"
            }
        ],

        "targets": [        
            {
                "name": "My test target",
                "type": "test"
            }
        ]
    }
}
```

### As boolean value

You can define if the feature is activated for all files of the underlying [package](https://github.com/mkloubert/vs-deploy/wiki#packages-) or not.

In that case the [target list](https://github.com/isaacs/node-glob) (`targets`) of the underlying package is used.

```json
{
    "deploy": {
        "packages": [
            {
                "name": "My project",

                "files": [
                    "/**/*.php"
                ],

                "syncWhenOpen": true,

                "targets": [ "My test target" ]
            }
        ],

        "targets": [        
            {
                "name": "My test target",
                "type": "test"
            }
        ]
    }
}
```

