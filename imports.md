[[Home]] >> [[Settings|Home#settings--]] >> Imports

# Imports

Defines one or more setting files to import.

```json
{
    "deploy": {
        "imports": [
            "${homeDir}/mySettings.json",

            {
                "from": "\\\\MyCompany\\MyProject\\teamSettngs.js",
                "description": "Settings from a shared folder"
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `description` | A description of the package. |
| `if` | One or more conditions (as JavaScript code) that defines if entry is available or not, similar to  [[values|values#code-]]. |
| `isFor` | A list of one or more (host)names that entry is for. |
| `merge` | Merge with parent settings or not. Default: `(true)` |
| `platforms` | One or more platform names the entry is for. s. [process.platform]
