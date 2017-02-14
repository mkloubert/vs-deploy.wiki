[[Home]] >> [[Targets|Home#targets-]] >> nativescript

# [!!!IN DEVELOPMENT!!!] NativeScript apps

Deploys a [NativeScript](https://www.nativescript.org/) app.

The following steps are done while a deployment:

1. Cleanup (remove platform and readd it, by executing `tns platform remove/add`)
2. Build (`tns build`)
3. Deploy (`tns deploy`)
4. Run (`tns run`)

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
                "description": "Deploys to an Android device",
                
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
| `release` | Deploy app in release mode or not. Default: `(false)` |
| `run` | Run `tns run` or not. Default: `(false)` |
| `runArgs` | One or more additional argument for `tns run`. |
| `tns` | The custom path to `tns`. Default: `tns` |
| `uglify` | A list of one or more [glob patterns](https://github.com/isaacs/node-glob) patterns, that define the files to uglify or `(true)` to uglify all files. Default: `(false)` |
