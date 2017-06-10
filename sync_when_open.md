[[Home]] >> [[Packages|Home#packages-]] >> Sync when open

# Sync when open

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

