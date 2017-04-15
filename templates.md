[[Home]] >> [[Settings|Home#settings--]] >> Templates

# Templates

Defines settings for handling templates and examples.

![Screenshot Template example](https://raw.githubusercontent.com/mkloubert/vs-deploy/master/img/demo8.gif)

```json
{
    "deploy": {
        "templates": {
            "sources": [
                "https://example.com/vs-deploy/my-templates-from-web.json",
                "E:/vs-deploy/my-local-templates.json"
            ]
        }
    }
}
```

| Name | Description |
| ---- | --------- |
| `allowUnparsedDocuments` | Allow unparsed (HTML) documents in internal web browser or not. Default: `(false)` |
| `footer`<sup>*</sup> | Path or URL to a HTML footer that should be inserted at the beginning inside the BODY tag of each (default) HTML document. |
| `header`<sup>*</sup> | Path or URL to a HTML header that should be inserted at the beginning inside the BODY tag of each (default) HTML document. |
| `showDefaults` | Show default sources or not. Default: `(true)` |
| `sources` | A list of one or more additional [source](#sources). |

<sup>* supports [[placeholders|values]]</sup>

## Sources

Have a look at the [vs-deploy.json](https://mkloubert.github.io/templates/vs-deploy.json) and [targets.json](https://mkloubert.github.io/templates/vs-deploy/targets.json) files, to get an idea about the structure of an repository.
