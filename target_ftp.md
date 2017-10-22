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
| `beforeUpload` | One or more [command to execute](#execute-commands-on-server) on the server BEFORE a file is going to be uploaded. | _(all)_ |
| `checkBeforeDeploy` | Check for newer files before a deployment starts or not.  Default: `(false)` | _(all)_ |
| `closing` | One or more [command to execute](#execute-commands-on-server) on the server BEFORE a connection is going to be closed. | _(all)_ |
| `connected` | One or more [command to execute](#execute-commands-on-server) on the server AFTER a connection has been established. | _(all)_ |
| `dir` | The remote directory on the server. Default: `/` | _(all)_ |
| `connTimeout` | How long (in milliseconds) to wait for the control connection to be established. Default: `10000` | `ftp` |
| `engine` | Engine to use. Possible values are [ftp](https://github.com/mscdex/node-ftp) or [jsftp](https://github.com/sergi/jsftp). Default: `ftp` | _(all)_ |
| `host` | The host address of the server. Default: `127.0.0.1` | _(all)_ |
| `keepalive` | How often (in milliseconds) to send a 'dummy' (NOOP) command to keep the connection alive. Default: `10000` |`ftp` |
| `password` | Password | _(all)_ |
| `pasvTimeout` | How long (in milliseconds) to wait for a PASV data connection to be established. Default: `10000` |`ftp` |
| `port` | The TCP port of the server. Default: `21` or `990` (`secure` = `(true)`) | _(all)_ |
| `promptForPassword` | Prompt for a password if not defined. Default: `(true)` | _(all)_ |
| `rejectUnauthorized` | s. [tls.connect()](https://nodejs.org/api/tls.html#tls_tls_connect_options_callback). Default: `(false)` |`ftp` |
| `secure` | Use secure connection or not. Default: `(false)` |`ftp` |
| `transformer`<sup>*</sup> | The path to the script that [[transforms data\|transform_data]] before it is send / after it has been downloaded. | _(all)_ |
| `transformerOptions` | Optional data for the transformer script. | _(all)_ |
| `uploaded` | One or more [command to execute](#execute-commands-on-server) on the server AFTER a file has been uploaded. | _(all)_ |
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

### Execute commands on server

This example shows how to execute [FTP commands](https://en.wikipedia.org/wiki/List_of_FTP_commands):

```json
{
    "deploy": {
        "targets": [
            {
                "type": "ftp",

                "host": "myhost.examples.com",
                "dir": "/var/www/my_package_files",

                "user": "tester", "password": "P@ssword123!",

                "connected": [
                    "NOOP"
                ],

                "beforeUpload": [
                    "DELE ${remote_name}"
                ]
            }
        ]
    }
}
```

#### beforeUpload / uploaded

The following placeholder / variables are supported:

| Name | Description | Example |
| ---- | --------- | --------- |
| `atime` | The [access time](https://nodejs.org/api/fs.html#fs_stat_time_values) of the local file. | `20170419125552` |
| `atime_full` | The [access time](https://nodejs.org/api/fs.html#fs_stat_time_values) of the local file with milliseconds. | `20170419125552.356` |
| `atime_full_utc` | The [UTC](https://en.wikipedia.org/wiki/Coordinated_Universal_Time) [access time](https://nodejs.org/api/fs.html#fs_stat_time_values) of the local file with milliseconds. | `20170419125552.356` |
| `atime_utc` | The [UTC](https://en.wikipedia.org/wiki/Coordinated_Universal_Time) [access time](https://nodejs.org/api/fs.html#fs_stat_time_values) of the local file. | `20170419125552` |
| `birthtime` | The [birth time](https://nodejs.org/api/fs.html#fs_stat_time_values) of the local file. | `20170419125552` |
| `birthtime_full` | The [birth time](https://nodejs.org/api/fs.html#fs_stat_time_values) of the local file with milliseconds. | `20170419125552.356` |
| `birthtime_full_utc` | The [UTC](https://en.wikipedia.org/wiki/Coordinated_Universal_Time) [birth time](https://nodejs.org/api/fs.html#fs_stat_time_values) of the local file with milliseconds. | `20170419125552.356` |
| `birthtime_utc` | The [UTC](https://en.wikipedia.org/wiki/Coordinated_Universal_Time) [birth time](https://nodejs.org/api/fs.html#fs_stat_time_values) of the local file. | `20170419125552` |
| `ctime` | The [change time](https://nodejs.org/api/fs.html#fs_stat_time_values) of the local file. | `20170419125552` |
| `ctime_full` | The [change time](https://nodejs.org/api/fs.html#fs_stat_time_values) of the local file with milliseconds. | `20170419125552.356` |
| `ctime_full_utc` | The [UTC](https://en.wikipedia.org/wiki/Coordinated_Universal_Time) [change time](https://nodejs.org/api/fs.html#fs_stat_time_values) of the local file with milliseconds. | `20170419125552.356` |
| `ctime_utc` | The [UTC](https://en.wikipedia.org/wiki/Coordinated_Universal_Time) [change time](https://nodejs.org/api/fs.html#fs_stat_time_values) of the local file. | `20170419125552` |
| `mode` | The file mode (octal) of the local file. | `666` |
| `mode_full` | The full file mode (octal) of the local file. | `100666` |
| `mode_decimal` | The file mode (decimal) of the local file. | `33206` |
| `mtime` | The [modified time](https://nodejs.org/api/fs.html#fs_stat_time_values) of the local file. | `20170419125552` |
| `mtime_full` | The [modified time](https://nodejs.org/api/fs.html#fs_stat_time_values) of the local file with milliseconds. | `20170419125552.356` |
| `mtime_full_utc` | The [UTC](https://en.wikipedia.org/wiki/Coordinated_Universal_Time) [modified time](https://nodejs.org/api/fs.html#fs_stat_time_values) of the local file with milliseconds. | `20170419125552.356` |
| `mtime_utc` | The [UTC](https://en.wikipedia.org/wiki/Coordinated_Universal_Time) [modified time](https://nodejs.org/api/fs.html#fs_stat_time_values) of the local file. | `20170419125552` |
| `remote_dir` | The path of the remote directory. | `/wwwroot/docs` |
| `remote_file` | The path of the remote file. | `/wwwroot/docs/test.html` |
| `remote_name` | The (base) name of the remote file. | `test.html` |
| `user` | The name of the user as defined in the settings. | `tester` |

#### closing / connected

The following placeholder / variables are supported:

| Name | Description | Example |
| ---- | --------- | --------- |
| `close_time`<sup>1</sup> | The close time. | `20170419125552` |
| `close_time_full`<sup>1</sup> | The close time with milliseconds. | `20170419125552.356` |
| `close_time_full_utc`<sup>1</sup> | The [UTC](https://en.wikipedia.org/wiki/Coordinated_Universal_Time) close time with milliseconds. | `20170419125552` |
| `close_time_utc`<sup>1</sup> | The [UTC](https://en.wikipedia.org/wiki/Coordinated_Universal_Time) close time with milliseconds. | `20170419125552.356` |
| `connection_time` | The connection time. | `20170419125552` |
| `connection_time_full` | The connection time with milliseconds. | `20170419125552.356` |
| `connection_time_full_utc` | The [UTC](https://en.wikipedia.org/wiki/Coordinated_Universal_Time) connection time with milliseconds. | `20170419125552` |
| `connection_time_utc` | The [UTC](https://en.wikipedia.org/wiki/Coordinated_Universal_Time) connection time with milliseconds. | `20170419125552.356` |
| `user` | The name of the user as defined in the settings. | `tester` |

<sup>1: only available for `closing`</sup>
