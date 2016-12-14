[[Home]] >> [[Targets|Home#targets-]] >> remote

# Remote machines like other VS Code instances

Deploys to a remote machine over a TCP connection.

If you want to receive files from a remote machine, you have to setup your VS Code as [[host|Home#host-]].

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
| `hosts` | One or more host to deploy to. |
| `transformer` | The optional path to the script that transforms the data of a file BEFORE it is send. s. [[Transform data|transform_data]] |
| `transformerOptions` | The data for the "data transformation", if needed. |
