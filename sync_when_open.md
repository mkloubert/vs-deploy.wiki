[[Home]] >> [[Packages|Home#packages-]] >> Sync when open

# Sync when open

## Settings

### As object

```json
{
    "deploy": {
        "packages": [
            {
                "name": "My project",
                
                "syncWhenOpen": {
                    "files": [
                        "/**/*.php"
                    ],

                    "target": "My test target"
                }
            }
        ],

        "targets": [        
            {
                "name": "My test target",
                "type": "test"
            }
        ]
    }
}
```

### As string (target name)

```json
{
    "deploy": {
        "packages": [
            {
                "name": "My project",

                "files": [
                    "/**/*.php"
                ],

                "syncWhenOpen": "My test target"
            }
        ],

        "targets": [        
            {
                "name": "My test target",
                "type": "test"
            }
        ]
    }
}
```

### As boolean value

```json
{
    "deploy": {
        "packages": [
            {
                "name": "My project",

                "files": [
                    "/**/*.php"
                ],

                "syncWhenOpen": true,

                "targets": [ "My test target" ]
            }
        ],

        "targets": [        
            {
                "name": "My test target",
                "type": "test"
            }
        ]
    }
}
```

