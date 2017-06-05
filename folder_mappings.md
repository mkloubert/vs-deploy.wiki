[[Home]] >> [[Targets|Home#targets-]] >> Folder mappings

# Folder mappings

```json
{
    "deploy": {
        "targets": [
            {
                // ...

                "mappings": [
                    {
                        "source": "/dist",
                        "target": "/"
                    }
                ]
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `source` | The source directory. |
| `target` | The directory on the target machine. |
| `isRegEx` | Indicates if `source` contains a regular expression nstead of a static string. Default: `(false)` |
