[[Home]] >> [[Settings|Home#settings--]] >> Values

# Values

Defines one or more values that can be accessed via placeholders, e.g.

```json
{
    "deploy": {
        "values": [
            {
                "name": "outputDir",
                "type": "code",
                "code": "require('os').homedir() + '/' + 'myOutputDir'"
            }
        ],

        "targets": [
            {
                "name": "My local target",
                "type": "local",

                "dir": "${outputDir}"
            }
        ]
    }
}
```