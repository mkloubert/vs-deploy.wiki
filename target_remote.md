[[Home]] >> [[Targets|Home#targets]] >> remote

# Remote machines like other VS Code instances

Deploys to a remote machine over a TCP connection.

![Demo Remote](https://raw.githubusercontent.com/mkloubert/vs-deploy/master/img/demo3.gif)

```json
{
    "deploy": {
        "targets": [
            {
                "type": "remote",
                "name": "My remote target",
                "description": "Some remote VS Code instances to deploy to",

                "hosts": ["localhost", "192.168.0.101", "192.168.0.101:5979"]
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `hosts` | One or more more host to deploy to. |
