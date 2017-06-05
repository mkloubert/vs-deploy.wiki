[[Home]] >> [[Targets|Home#targets-]] >> Folder mappings

# Folder mappings

In the following example, all files inside `/dist` folder of the workspace will be deployed to `/my_package_files` of the FTP server instead of `/my_package_files/dist`.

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

You also can use [regular expressions](https://en.wikipedia.org/wiki/Regular_expression) for the sources:

```json
{
    "deploy": {
        "targets": [
            {
                // ...

                "dir": "/my_package_files",

                "mappings": [
                    {
                        "source": "^(\/dist\/app)([0-9]+)",
                        "isRegEx": true,

                        "target": "/app/${2}"
                    }
                ]
            }
        ]
    }
}
```

The upper example will deploy all files in `/dist/app1` to `/my_package_files/app/1`, `/dist/app5979` to `/my_package_files/app/5979`, `/dist/app1781` to `/my_package_files/app/1781` etc.

| Name | Description |
| ---- | --------- |
| `isRegEx` | Indicates if `source` contains a [regular expression](https://en.wikipedia.org/wiki/Regular_expression) instead of a static value. Default: `(false)` |
| `source`<sup>*</sup> | The source directory. |
| `target`<sup>**</sup> | The directory on the target machine. |

<sup>* supports [[placeholders|values]]</sup><br />
<sup>** supports [[placeholders|values]], but only if `isRegEx` = `(true)`</sup>
