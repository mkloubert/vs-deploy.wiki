[[Home]] >> [[Targets|Home#targets-]] >> test

# Test / mock

A mock deployer that only displays what files would be deployed.

This is a good tool to check package configuration.

```json
{
    "deploy": {
        "targets": [
            {
                "type": "test",
                "name": "My test target",
                "description": "A test target"
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `checkBeforeDeploy` | Check for newer files before a deployment starts or not.  Default: `(false)` |
| `transformer`<sup>*</sup> | The path to the script that [[transforms data\|transform_data]] before it is handled. |
| `transformerOptions` | Optional data for the transformer script. |

<sup>* supports [[placeholders|values]]</sup>
