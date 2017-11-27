[[Home]] >> [[Targets|Home#targets-]] >> slack

# Slack

[Uploads](https://api.slack.com/methods/files.upload) to a [Slack](https://slack.com) workspace / channel.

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
| `channels` | One or more channel IDs to deploy to. |
| `token` | The [API token](https://api.slack.com/custom-integrations) to use. |
