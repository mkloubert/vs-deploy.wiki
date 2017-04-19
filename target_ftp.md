[[Home]] >> [[Targets|Home#targets-]] >> ftp

# FTP

Deploys to a FTP server.

## Table of contents

1. [Settings](#settings-)
2. [Known issues](#known-issues-)
3. [Examples](#examples-)
   * [Azure](#azure-)

## Settings [[&uarr;](#table-of-contents)]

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

| Name | Description | Supported engine(s) |
| ---- | --------- |:---------:|
| `checkBeforeDeploy` | Check for newer files before a deployment starts or not.  Default: `(false)` | _(all)_ |
| `dir` | The remote directory on the server. Default: `/` | _(all)_ |
| `connTimeout` | How long (in milliseconds) to wait for the control connection to be established. Default: `10000` | `ftp` |
| `engine` | Engine to use. Possible values are [ftp](https://github.com/mscdex/node-ftp) or [jsftp](https://github.com/sergi/jsftp). Default: `ftp` | _(all)_ |
| `host` | The host address of the server. Default: `127.0.0.1` | _(all)_ |
| `keepalive` | How often (in milliseconds) to send a 'dummy' (NOOP) command to keep the connection alive. Default: `10000` |`ftp` |
| `password` | Password | _(all)_ |
| `pasvTimeout` | How long (in milliseconds) to wait for a PASV data connection to be established. Default: `10000` |`ftp` |
| `port` | The TCP port of the server. Default: `21` or `990` (`secure` = `(true)`) | _(all)_ |
| `secure` | Use secure connection or not. Default: `(false)` |`ftp` |
| `transformer`<sup>*</sup> | The path to the script that [[transforms data|transform_data]] before it is send / after it has been downloaded. | _(all)_ |
| `transformerOptions` | Optional data for the transformer script. | _(all)_ |
| `user` | Username. Default: `anonymous` | _(all)_ |

<sup>* supports [[placeholders|values]]</sup>

## Known issues [[&uarr;](#table-of-contents)]

* In some cases, pulling files does not work with [ftp module](https://github.com/mscdex/node-ftp) module (s. [issue](https://github.com/mscdex/node-ftp/issues/180)), that is used by default. This is why you should try to set `engine` property to [jsftp](https://github.com/sergi/jsftp).

## Examples [[&uarr;](#table-of-contents)]

### Azure [[&uarr;](#examples--)]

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
