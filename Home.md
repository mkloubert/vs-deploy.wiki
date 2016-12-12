## Targets

A target describes where a file or package should be transfered to.

The extension supports the following destination types:

* [[Apps / executables / scripts (bash, batch, e.g.)|target_app]]
* [[External Node.js based scripts|target_script]]
* [[FTP|target_ftp]]
* [[Local or shared network folders inside a LAN|target_local]]
* [[Mail (SMTP)|target_mail]]
* [[Remote machines like other VS Code instances|target_remote]]
* [[SFTP|target_sftp]]
* [[ZIP files|target_zip]]

An additional target is [test](target_test) which is a good tool to check package configuration.

Add the subsection `targets` in your `.vscode/settings.json` file and add one or more entry:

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
            },
            {
                "type": "ftp",
                "name": "My FTP folder",
                "description": "A FTP folder",
                "dir": "/my_package_files",
                "host": "localhost", "port": 21,
                "user": "anonymous", "password": "",
                "deployed": [
                    {
                        "target": "https://github.com/mkloubert"
                    }
                ]
            },
            {
                "type": "local",
                "name": "My local folder",
                "description": "A local folder",
                "dir": "E:/test/my_package_files"
            },
            {
                "type": "local",
                "name": "My network folder",
                "description": "A SMB shared network folder",
                "dir": "\\\\MyServer\\my_package_files"
            },
            {
                "type": "zip",
                "name": "My ZIP file",
                "description": "Create a ZIP file in a target directory",
                "target": "E:/test"
            },
            {
                "type": "mail",
                "name": "My mail server",
                "description": "An email deployer",
                "host": "smtp.example.com", "port": 465,
                "secure": true, "requireTLS": true,
                "user": "mkloubert@example.com", "password": "P@assword123!",
                "from": "mkloubert@example.com",
                "to": "tm@example.com, ys@example.com"
            },
            {
                "type": "script",
                "name": "My script",
                "description": "A deploy script",
                "script": "E:/test/deploy.js",
                "options": {
                    "TM": 5979,
                    "MK": "23979"
                }
            },
            {
                "type": "remote",
                "name": "My remote target",
                "description": "Some remote VS Code instances to deploy to",
                "hosts": ["localhost", "192.168.0.101", "192.168.0.101:5979"]
            },
            {
                "type": "app",
                "name": "My App",
                "description": "An app to call",
                "app": "E:/test/deploy.cmd",
                "arguments": ["a", "b", "c"]
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `deployed` | The operations that should be invoked AFTER ALL files have been deployed successfully. |
| `description` | The description of the target. |
| `name` | The name of the target. |
| `sortOrder` | An optional number to sort the target elements. Default: `0` |
| `type` | The type. |

### deployed

The operations that should be invoked AFTER ALL files have been deployed successfully.

```json
{
    "deploy": {
        "targets": [
            {
                "type": "ftp",
                "name": "My FTP folder",
                "description": "A FTP folder",
                "dir": "/my_package_files",
                "host": "localhost", "port": 21,
                "user": "anonymous", "password": "",

                "deployed": [
                    {
                        "target": "https://github.com/mkloubert"
                    }
                ]
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `type` | The type. Default: `open` |

##### open

| Name | Description |
| ---- | --------- |
| `target` | The thing that should be opened. Can be a URL, file or executable. |

## Host

You can run your VS Code instance into a `host mode`, what means that you are able to receive files from a remote machine via a TCP network connection.

```json
{
    "deploy": {
        "host": [
            {
                "dir": "./files_from_remotes",
                "maxMessageSize": 134217727,
                "port": 5979
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `dir` | The directory where incoming files should be stored. Default: `./` |
| `maxMessageSize` | Maximum size of one remote file message. Default: `16777215` |
| `port` | The TCP port the host should be listen on. Default: `23979` |
