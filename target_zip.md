[[Home]] >> [[Targets|Home#targets]] >> zip

# ZIP files

Deploys to a ZIP file.

```json
{
    "deploy": {
        "targets": [
            {
                "type": "zip",
                "name": "My ZIP file",
                "description": "Create a ZIP file in a target directory",
                "target": "E:/test"
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `open` | Open file after is been created or not. Default: `(true)` |
| `target` | The target directory of the new ZIP file. Default: `./` |
