[[Home]] >> [[Targets|Home#targets-]] >> each

# Each / loop

Iterates over a list of values and writes them to properties of one or more target, by deploying to them for each of that values.

The following examples iterates over the 3 values of `My SFTP server` (s. `from`).

The target writes its values to the `dir` property (s. `to`) of `A SFTP folder template` and starts a deployment for each of them.

```json
{
    "deploy": {
        "targets": [
            {
                "type": "each",
                "name": "My SFTP server",

                "description": "Deploys to 'A SFTP folder template' for each of its values.",

                "from": [
                    "/home/myApp/dev_envs/dev1",
                    "/home/myApp/dev_envs/dev2",
                    "/home/myApp/dev_envs/dev3"
                ],

                "to": [ "dir" ],

                "targets": [ "A SFTP folder template" ]
            },

            {
                "type": "sftp",
                "name": "A SFTP folder template",
                
                "description": "All values of 'My SFTP server' will be written to the 'dir' property of this target.",
                
                "host": "sandbox_srv", "port": 22,
                "user": "mkloubert",
                "privateKey": "/users/admin/.ssh/id_rsa",

                "isHidden": true
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `from`<sup>*</sup> | A list of (source) values or the path to a [JSON](https://en.wikipedia.org/wiki/JSON) file that contains the values. |
| `to` | One or more property names of the target's settings where to write the values to. |
| `targets` | One or more target (name) to deploy. |
| `usePlaceholders` | Use [[placeholders|values]] for the source values or not. |

<sup>* supports [[placeholders|values]]</sup>
