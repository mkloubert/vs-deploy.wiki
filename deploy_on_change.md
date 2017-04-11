[[Home]] >> [[Packages|Home#packages-]] >> Deploy on change

# Deploy on change

For example: You develope a website and you use preprocessors like [less](http://lesscss.org/) or JavaScript compilers like [TypeScript](https://www.typescriptlang.org/).

In combination with extensions like [Easy LESS](https://marketplace.visualstudio.com/items?itemName=mrcrowl.easy-less), you can create CSS output automatically, when you save your LESS files in VS Code.

The problem is, that you have to deploy the CSS files manually.

And this is "deploy on change" feature is for!

You can define a list of files, using [glob patterns](https://github.com/isaacs/node-glob), that should be deployed when they are changed (by you or something else) and the editor deploys it for you, based on your [[package settings|Home#packages-]]!

```json
{
    "deploy": {
        "packages": [
            {
                "name": "My project",
                
                "deployOnChange": {
                    "files": [
                        "/**/*.css",
                        "/**/*.js"
                    ],
                    "exclude": [
                        "/**/*.less",
                        "/**/*.ts"
                    ],
                    "useTargetList": true
                },

                "files": [
                    "wwwroot/**/*.html",
                    "wwwroot/**/*.php"
                ],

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

In that example, all `.css` and `.js` files will be deployed to `My test target` if they are changed.

You also can set `deployOnChange` to `(true)`, what means, that you have to setup `deployOnSave` property.

If you DO NOT set `useTargetList` to `(true)`, you have to setup `deployOnSave` property.
