[[Home]] >> [[Targets|Home#targets-]] >> ftp

# FTP

Deploys to a FTP server.

## Table of contents

1. [Settings](#settings-)
2. [Examples](#examples--)
   * [Azure](#azure--)

## Settings  [[&uarr;](#table-of-contents)]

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
| `connTimeout` | How long (in milliseconds) to wait for the control connection to be established. Default: `10000` |
| `host` | The host address of the server. Default: `127.0.0.1` |
| `keepalive` | How often (in milliseconds) to send a 'dummy' (NOOP) command to keep the connection alive. Default: `10000` |
| `password` | Password |
| `pasvTimeout` | How long (in milliseconds) to wait for a PASV data connection to be established. Default: `10000` |
| `port` | The TCP port of the server. Default: `21` or `990` (`secure` = `(true)`) |
| `secure` | Use secure connection or not. Default: `(false)` |
| `user` | Username. Default: `anonymous` |

## Examples  [[&uarr;](#table-of-contents)]

### Azure  [[&uarr;](#examples--)]

For an Azure website like `http://nameofyoursite.azurewebsites.net`:

```json
{
    "deploy": {
        "targets": [
            {
                "type": "ftp", "name": "FTP",
                "host": "waws-prod-sn1-053.ftp.azurewebsites.windows.net",
                "user": "nameofyoursite\\$nameofyoursite",
                "password": "sOmeCrYPTicL00kIngStr1nG",
                "dir": "/site/wwwroot"
            }
        ]
    }
}
```

You can find more information in [this article](https://weblogs.asp.net/bleroy/azure-web-sites-ftp-credentials).
