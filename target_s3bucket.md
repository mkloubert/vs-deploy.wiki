[[Home]] >> [[Targets|Home#targets-]] >> s3bucket

# Amazon AWS S3 buckets

Deploys to an Amazon AWS S3 bucket.

**HINT:** By default, before you can use it, you have to create a `credentials` file in your user folder of your operating system with the access keys. Read [Configuring the Access Keys](https://docs.aws.amazon.com/sdk-for-javascript/v2/developer-guide/getting-started-nodejs.html#getting-started-nodejs-configure-keys) to learn more.

But you also have the chance to define a [custom credential provider](#credentials).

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
| `acl` | The ACL for the files in bucket, s. [Access Control List (ACL) Overview](https://docs.aws.amazon.com/en_us/AmazonS3/latest/dev/acl-overview.html#canned-acl). Default: `public-read` |
| `bucket` | The name of the bucket to deploy to. |
| `checkBeforeDeploy` | Check for newer files before a deployment starts or not.  Default: `(false)` |
| `contentType` | Defines the content type for all files explicit. |
| `credentials` | The credentials to use. |
| `detectMime` | Detect the MIME type for a file automatically or not. Default: `(true)` |
| `dir` | The directory inside the bucket where to deploy to. Default: `/` |
| `transformer`<sup>*</sup> | The path to the script that [[transforms data\|transform_data]] before it is send / after it has been downloaded. |
| `transformerOptions` | Optional data for the transformer script. |

<sup>* supports [[placeholders|values]]</sup>

## credentials

| Name | Description |
| ---- | --------- |
| `config` | The configuration data for the credential provider (class constructor). |
| `type` | The credential provider to use. Default: `shared` |

### type

The following providers are supported:

| Name | Description | Class in [AWS SDK](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/index.html) |
| ---- | --------- | --------- |
| `cognito` | Represents credentials retrieved from STS Web Identity Federation using the Amazon Cognito Identity service. | [CognitoIdentityCredentials](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/CognitoIdentityCredentials.html) |
| `ec2` | Represents credentials received from relative URI specified in the ECS container. | [ECSCredentials](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/ECSCredentials.html) |
| `ec2meta` | Represents credentials received from the metadata service on an EC2 instance. | [EC2MetadataCredentials](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/EC2MetadataCredentials.html) |
| `environment` | Represents credentials from the environment. | [EnvironmentCredentials](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/EnvironmentCredentials.html) |
| `file` | Represents credentials from a JSON file on disk. | [FileSystemCredentials](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/FileSystemCredentials.html) |
| `saml` | Represents credentials retrieved from STS SAML support. | [SAMLCredentials](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/SAMLCredentials.html) |
| `shared` | Represents credentials loaded from shared credentials file. | [SharedIniFileCredentials](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/SharedIniFileCredentials.html) |
| `temp` | Represents temporary credentials retrieved from 'AWS.STS'. | [TemporaryCredentials](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/TemporaryCredentials.html) |
| `web` | Represents credentials retrieved from STS Web Identity Federation support. | [WebIdentityCredentials](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/WebIdentityCredentials.html) |
