[[Home]] >> [[Targets|Home#targets-]] >> Operations

# Operations

This page describes the supported operation types that can be defined with `beforeDeploy` and `deployed` properties inside a [[target|Home#targets-]].

## Table of contents

* [open](#open-)
* [wait](#wait-)

### open [[&uarr;](#table-of-contents)]

Opens a target, like an executable or a website.

```json
{
    "deploy": {
        "targets": [
            {
                "type": "test",
                "name": "This is a test",

                "deployed": [
                    {
                        "type": "open",
                        "target": "https://github.com/mkloubert"
                    }
                ]
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `arguments` | A list of one or more optional arguments for the execution. |
| `target` | The thing that should be opened. Can be a URL, file or executable. |
| `wait` | Wait until execution has been finished or not. Default: `(true)` |

### wait [[&uarr;](#table-of-contents)]

Waits a number of milliseconds, before the next operation is executed.

```json
{
    "deploy": {
        "targets": [
            {
                "type": "test",
                "name": "This is a test",

                "deployed": [
                    {
                        "type": "wait",
                        "time": 1000
                    }
                ]
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `time` | The number of milliseconds to wait before next operation is invoked. |

## webdeploy

Executes Microsoft's [Web Deploy tool](https://technet.microsoft.com/en-us/library/d860fa74-738a-4f09-87f6-66c6705145f9) (msdeploy).


