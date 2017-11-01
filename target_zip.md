[[Home]] >> [[Targets|Home#targets-]] >> zip

# ZIP files

Deploys to a ZIP file.

![Demo ZIP](https://raw.githubusercontent.com/mkloubert/vs-deploy/master/img/demo4.gif)

```json
{
    "deploy": {
        "targets": [
            {
                "type": "zip",
                "name": "My ZIP file",
                "description": "Create a ZIP file in a target directory",

                "open": false,
                "target": "E:/test"
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `checkBeforeDeploy` | Check for newer files before a deployment starts or not.  Default: `(false)` |
| `fileName`<sup>*</sup> | The custom filename to use. Otherwise an automatic filename is generated. |
| `open` | Open file after is been created or not. Default: `(true)` |
| `target`<sup>*</sup> | The target directory of the new ZIP file. Default: `./` |
| `transformer`<sup>*</sup> | The path to the script that [[transforms data\|transform_data]] before it is saved / after it has been extracted. |
| `transformerOptions` | Optional data for the transformer script. |

<sup>* supports [[placeholders|values]]</sup>
