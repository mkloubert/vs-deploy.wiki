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
