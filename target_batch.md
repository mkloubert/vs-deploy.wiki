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
                "type": "batch",
                "name": "My batch",
                "description": "Deploys to 'Online' and 'Backup' in one operation",
                "targets": ["Online", "Backup"]
            },

            {
                "name": "Online",
                "type": "sftp",
                "description": "A folder on a SFTP server",

                "host": "example.com",
                "user": "tester", "password": "P@assword123!"
            },
            {
                "name": "Backup",
                "type": "local",
                "description": "Local path of 'backup' files",

                "dir": "/deploy_backup_path",
                "empty": true
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `targets` | A list of one or more names of other targets to deploy to. |
