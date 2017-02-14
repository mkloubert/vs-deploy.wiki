[[Home]] >> [[Targets|Home#targets-]] >> api

# REST APIs

Deploys to a REST API that is compatible to [vs-rest-api](https://github.com/mkloubert/vs-rest-api).

```json
{
    "deploy": {
        "targets": [
            {
                "type": "api",
                "name": "My REST API",
                "description": "Deploys to a vs-rest-api",

                "host": "vscode.example.com",
                "user": "mkloubert", "password": "P@ssword123!"
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `host` | The host to deploy to. Default: `127.0.0.1` |
| `isSecure` | Use secure HTTP or not. Default: `(false)` |
| `password` | The password for basic authentication. |
| `port` | The TCP of the API host. Default: `1781` |
| `user` | The username for basic authentication. |
