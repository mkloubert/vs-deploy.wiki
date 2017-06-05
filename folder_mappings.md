[[Home]] >> [[Targets|Home#targets-]] >> Folder mappings

# Folder mappings

```json
{
    "deploy": {
        "targets": [
            {
                "type": "ftp",

                "host": "ftp.example.com", "port": 21,
                "user": "mkloubert", "password": "P@assword123!",

                "dir": "/my_package_files",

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
