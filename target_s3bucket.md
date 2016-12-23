[[Home]] >> [[Targets|Home#targets-]] >> s3bucket

# Amazon AWS S3 buckets

Deploys to an Amazon AWS S3 bucket.

Before you can use it, you have to create a `credentials` file in your user folder of your operating system with the access keys. Read [Configuring the Access Keys](https://docs.aws.amazon.com/sdk-for-javascript/v2/developer-guide/getting-started-nodejs.html#getting-started-nodejs-configure-keys) to learn more.

```json
{
    "deploy": {
        "targets": [
            {
                "type": "s3bucket",
                "name": "My S3 bucket",

                "bucket": "my-bucket"
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `acl` | The ACL for the files in bucket. Default: `public-read` |
| `bucket` | The name of the bucket to deploy to. |
| `dir` | The directory inside the bucket where to deploy to. Default: `/` |
