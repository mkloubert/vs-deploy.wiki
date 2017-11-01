[[Home]] >> [[Targets|Home#targets-]] >> local

# Local or shared network folders inside a LAN

Deploys to a local folder or a shared folder (like SMB) inside your LAN.

```json
{
    "deploy": {
        "targets": [
            {
                "type": "local",
                "name": "My local folder",
                "description": "A local folder",

                "dir": "E:/test/my_package_files"
            },
            {
                "type": "local",
                "name": "My network folder",
                "description": "A SMB shared network folder",

                "dir": "\\\\MyServer\\my_package_files"
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `checkBeforeDeploy` | Check for newer files before a deployment starts or not.  Default: `(false)` |
| `dir`<sup>*</sup> | The target directory. |
| `empty` | Empty target directory BEFORE deploy or not. Default: `(false)` |
| `transformer`<sup>*</sup> | The path to the script that [[transforms data\|transform_data]] before it is saved / after it has been loaded. |
| `transformerOptions` | Optional data for the transformer script. |

<sup>* supports [[placeholders|values]]</sup>
