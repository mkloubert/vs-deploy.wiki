[[Home]] >> [[Targets|Home#targets-]] >> sftp

# SFTP

Deploys to a SFTP server.

![Demo SFTP](https://raw.githubusercontent.com/mkloubert/vs-deploy/master/img/demo.gif)

```json
{
    "deploy": {
        "targets": [
            {
                "type": "sftp",
                "name": "My SFTP folder",
                "description": "A SFTP folder",

                "dir": "/my_package_files",
                "host": "localhost", "port": 22,
                "user": "tester", "password": "password"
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
| `port` | The TCP port of the server. Default: `22` |
| `user` | Username. Default: `anonymous` |
