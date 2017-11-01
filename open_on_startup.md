[[Home]] >> [[Settings|Home#settings--]] >> Open on startup

# Open on startup

Defines a list of files to open at startup.

```json
{
    "deploy": {
        "open": [
            {
                "closeOthers": true,
                "files": [
                    "/styles/*.*"
                ],
                "exclude": [
                    "/styles/*.css"
                ]
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `closeOthers` | Close other opened files or not. Default: `(false)` |
| `exclude` | Files to exclude (s. [node-glob](https://github.com/isaacs/node-glob)). |
| `files` | Files to open (s. [node-glob](https://github.com/isaacs/node-glob)). |
| `if` | One or more conditions (as JavaScript code) that defines if file(s) should be opened or not, similar to  [[values\|values#code-]]. |
| `isFor` | An optional list of one or more (host)names that filter is visible for. |
| `useGitIgnoreStylePatterns` | Also check directory patterns, like in `.gitignore` files, or not. Default: `(true)` |
