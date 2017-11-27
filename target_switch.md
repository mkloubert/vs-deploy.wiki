[[Home]] >> [[Targets|Home#targets-]] >> switch

# Switch

Switches between existing [targets](home#targets-).

You can change the state of a switch by using the `Deploy: Change switch` (`extension.deploy.changeSwitch`) command or a [button](#button).

```json
{
    "deploy": {
        // ...

        "targets": [
            {
                "name": "My SFTP switch",
                "type": "switch",

                "options": [
                    {
                        "name": "Server 1",
                        "targets": [ "sftp1" ],

                        "isDefault": true
                    },

                    {
                        "name": "Server 2",
                        "targets": [ "sftp2" ]
                    }
                ]
            },

            {
                "name": "sftp1",
                "type": "sftp",
                
                // ...
            },
            {
                "name": "sftp2",
                "type": "sftp",
                
                // ...
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `button` | If defined: Displays a [button](#button) in the status bar. Can also be a boolean value to indicate if a button should be displayed or not. Default: `(false)` |
| `options` | One or more [option](#options). Can also be one or more string which the [targets](home#targets-) to deploy to. |

## Button

```json
{
    "deploy": {
        // ...

        "targets": [
            {
                "name": "My SFTP switch",
                "type": "switch",

                "button": {
                    "color": "#ffff00",
                    "text": "${selectedSwitch}: ${selectedSwitchOption}",
                    "tooltip": "Click here to change the current option of that switch..."
                }

                // ...
            },

            // ...
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `color` | The custom text color. Default: `#ffffff` |
| `enabled` | Enable button or not. Default: `(true)` |
| `isRight` | Put button on the right side or not. Default: `(false)` |
| `priority` | The priority. |
| `text`<sup>*</sup> | The custom text. |
| `tooltip`<sup>*</sup> | The custom tooltip. |

<sup>* supports [[placeholders|values]]</sup>

### Additional [[placeholders|values]]

| Name | Description |
| ---- | --------- |
| `selectedSwitch` | The name of the current switch. |
| `selectedSwitchOption` | The name of the selected switch option. |

## Options

| Name | Description |
| ---- | --------- |
| `description` | The description. |
| `isDefault` | Is default option or not. Default: `(false)` |
| `name` | The (display) name. |
| `sortOrder` | An optional number or object to sort the option elements. If this value is an object, it is searched for a property that contains the name of the current machine, by using its value as sort value. Default: `0` |
| `targets` | One or more [target](home#targets-) (names) to deploy to. |
