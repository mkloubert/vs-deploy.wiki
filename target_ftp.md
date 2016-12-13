[[Home]] >> [[Targets|Home#targets-]] >> ftp

# FTP

Deploys to a FTP server.

```json
{
    "deploy": {
        "targets": [
            {
                "type": "ftp",
                "name": "My FTP folder",
                "description": "A FTP folder",

                "dir": "/my_package_files",
                "host": "ftp.example.com", "port": 21,
                "secure": false,
                "user": "mkloubert", "password": "P@assword123!"
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `dir` | The remote directory on the server. Default: `/` |
| `host` | The host address of the server. Default: `127.0.0.1` |
| `password` | Password |
| `port` | The TCP port of the server. Default: `21` or `990` (`secure` = `(true)`) |
| `secure` | Use secure connection or not. Default: `(false)` |
| `user` | Username. Default: `anonymous` |
