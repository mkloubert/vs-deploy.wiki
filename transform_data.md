# Transform data

You can "transform" data (of a file) before it is send, or after it has been received from a source.

This is useful if you want to encrypt the data before it is send to a destination over a network connection and decrypt it after is has been received at the destination, e.g.

To do this, you have to create a JavaScript file that has the following skeleton:

```javascript
// this function is used to RESTORED transformed
// data back into its origin format
// 
// if not defined, the 'transformData()' function is used
function restoreData(ctx) {
    return new Promise(function(resolve, reject) {
        try {
            // we except Base64 encoded data here
            var base64 = ctx.data.toString('ascii');

            // return decoded data
            resolve(new Buffer(base64, 'base64'));
        }
        catch (e) {
            reject(e);  // some one has send us
                        // invalid data
        }
    });
}
exports.restoreData = restoreData;

// this function is used to TRANSFORM unhandled
// data into a new format
// 
// if not defined, the 'restoreData()' function is used
function transformData(ctx) {
    return new Promise(function(resolve, reject) {
        try {
            // we simply encode the "original" data
            // to a Base64 string
            var base64 = ctx.data.toString('base64');

            // return encoded data
            resolve(new Buffer(base64, 'ascii'));
        }
        catch (e) {
            reject(e);
        }
    });
}
exports.transformData = transformData;
```

In plugins, like [[HTTP|target_http]] or [[Remote|target_remote]], you can define now the path to your new script and give it additional data, if needed:

```json
{
    "deploy": {
        "targets": [
            {
                "type": "http",
                "name": "My HTTP service",
                "description": "A HTTP service on a HTTP server, e.g.",

                "url": "https://host.example.com/webdav/?file=${VSDeploy-File}",

                "transformer": "/the/path/to/your/transformer_script.js",
                "transformerOptions": "Any data or object to submit to the functions"
            }
        ]
    }
}
```

## ctx parameters

The `ctx` arguments have the following structure (for `DataTransformerMode` enum see [contracts.ts](https://github.com/mkloubert/vs-deploy/blob/master/src/contracts.ts) file):

```typescript
/**
 * The context of data transformer.
 */
interface DataTransformerContext {
    /**
     * The data to transform.
     */
    data: Buffer;
    /**
     * The mode.
     */
    mode: DataTransformerMode;
    /**
     * The optional options for transformation (s. 'transformerOptions').
     */
    options?: any;
}
```
