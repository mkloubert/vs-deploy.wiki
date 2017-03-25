[[Home]] >> [[Settings|Home#settings--]] >> Values

# Values

Defines one or more values that can be accessed via placeholders, e.g.

```json
{
    "deploy": {
        "values": [
            {
                "name": "outputDir",
                "type": "code",
                "code": "require('os').homedir() + '/' + 'myOutputDir'"
            }
        ],

        "targets": [
            {
                "name": "My local target",
                "type": "local",

                "dir": "${outputDir}"
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `description` | An optional description for the value. |
| `isFor` | A list of one or more (host)names that value is for. |
| `name` | The name of the value. |
| `platforms` | One or more platform names the value is for. s. [process.platform](https://nodejs.org/api/process.html#process_process_platform) |
| `type` | The type. Default: `static` |

The extension provides the following pre-defined values:

| Name | Description |
| ---- | --------- |
| `cwd` | The current directory of the process. |
| `homeDir` | The home directory of the current user. |
| `workspaceRoot` | The root directory of the workspace. |

## Table of contents

* [code](#code-)
* [env](#env-)
* [static](#static-)

### env [[&uarr;](#table-of-contents)]

A value that accesses an environment variable.

```json
{
    "deploy": {
        "values": [
            {
                "name": "outputDir",
                "type": "code",
                "code": "require('os').homedir() + '/' + 'myOutputDir'"
            }
        ],

        "targets": [
            {
                "name": "My local target",
                "type": "local",

                "dir": "${outputDir}"
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `code` | The (JavaScript) code to execute. |

Inside the code, you can access the following variables:

| Name | Description |
| ---- | --------- |
| `$cwd` | The current directory of the process. |
| `$homeDir` | The home directory of the current user. |
| `$me` | The value object. |
| `$workspaceRoot` | The root directory of the workspace. |

### static [[&uarr;](#table-of-contents)]

A static value.

```json
{
    "deploy": {
        "values": [
            {
                "name": "USERPROFILE",
                "alias": "outputDir",
                "type": "env"
            }
        ],

        "targets": [
            {
                "name": "My local target",
                "type": "local",

                "dir": "${outputDir}"
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `alias` | An optional, custom alias for the value name. If not define: `name` is used. |
| `name` | The name of the environment variable. |

### static [[&uarr;](#table-of-contents)]

A static value.

```json
{
    "deploy": {
        "values": [
            {
                "name": "outputDir",
                "description": "Output directory for Microsoft Windows",

                "value": "C:/Users/mkloubert/myOutputDir",
                "platforms": "win32"
            },
            {
                "name": "outputDir",
                "description": "Output directory for MacOS",

                "value": "/Applications/MyWebServer/etc/apps/MyApp",
                "platforms": "darwin"
            },
            {
                "name": "outputDir",
                "description": "Output directory for Linux",

                "value": "/home/mkloubert/myOutputDir",
                "platforms": "linux"
            }
        ],

        "targets": [
            {
                "name": "My local target",
                "type": "local",

                "dir": "${outputDir}"
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `value` | The value. |
