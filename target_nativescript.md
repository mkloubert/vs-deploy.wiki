[[Home]] >> [[Targets|Home#targets-]] >> nativescript

# NativeScript apps

Deploys a [NativeScript](https://www.nativescript.org/) app.

```json
{
    "deploy": {
       "platforms": [
            {
                "name": "My NativeScript app",
                "description": "Deploys a NativeScript app",
                "noNode": true
            }
        ],

        "targets": [
            {
                "type": "nativescript",
                "name": "My Android device",
                "description": "Deploys an Android device",
                
                "platform": "android"
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `build` | Run `tns build` or not. Default: `(false)` |
| `buildArgs` | One or more additional argument for `tns build`. |
| `cleanup` | Cleanup platform or not. Default: `(false)` |
| `deploy` | Run `tns deploy` or not. Default: `(false)` |
| `deployArgs` | One or more additional argument for `tns deploy`. |
| `platform` | The target platform. |
| `run` | Run `tns run` or not. Default: `(false)` |
| `runArgs` | One or more additional argument for `tns run`. |
| `tns` | The custom path to `tns`. Default: `tns` |
