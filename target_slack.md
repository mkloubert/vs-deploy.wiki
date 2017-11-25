[[Home]] >> [[Targets|Home#targets-]] >> slack

# [!!!IN DEVELOPMENT!!!] Slack

[Uploads](https://api.slack.com/methods/files.upload) to a slack workspace.

```json
{
    "deploy": {
        // ...

        "targets": [
            {
                "name": "My Slack workspace",
                "type": "slack",
                
                "token": "<YOUR API TOKEN>",
                "channels": "A1B2C3D4E"
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `channels` | One or more channel IDs, separated by comma. |
| `token` | The [API token](https://api.slack.com/custom-integrations) to use. |
