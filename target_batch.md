[[Home]] >> [[Targets|Home#targets-]] >> batch

# Batch

Deploys to one or more other target.

```json
{
    "deploy": {
        "packages": [
            {
                "name": "My aweseome package",
                "exclude": [
                    ".deploy/**",
                    ".vscode/**"
                ]
            }
        ],

        "targets": [
            {
                "type": "local",
                "name": "Online",
                "description": "Local path of 'online' files",
                "dir": "/deploy_online_path"
            },
            {
                "type": "local",
                "name": "Backup",
                "description": "Local path of 'backup' files",
                "dir": "/deploy_backup_path"
            },

            {
                "type": "batch",
                "name": "My batch",
                "description": "Deploys to 'Online' and 'Backup' in one operation",
                "targets": ["Online", "Backup"]
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `targets` | A list of one or more names of other targets to deploy to. |
