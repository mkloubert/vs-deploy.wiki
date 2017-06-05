[[Home]] >> [[Targets|Home#targets-]] >> Folder mappings

# Folder mappings

In the following example, all files inside `/dist` folder of the workspace will be deployed to `/` of the FTP server.

All other files will be deployed to `/my_package_files`.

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
