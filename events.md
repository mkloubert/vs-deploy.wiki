[[Home]] >> [[Settings|Home#settings--]] >> Events

# Events

Defines one or more global events, as used in [[commands|commands]], e.g.

```json
{
    "deploy": {
        "events": [
            {
                "name": "myEvent",
                "script": "./myEvent.js"
            }
        ]
    }
}
```

A script must have a public / exported `raiseEvent()` function:

```javascript
exports.raiseEvent = function(args) {
    // your code
}
```

`args` uses the [EventModuleExecutorArguments](https://mkloubert.github.io/vs-deploy/interfaces/_contracts_.eventmoduleexecutorarguments.html) interface.

You can return a number (sync execution), a [Promise](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Promise) or nothing (default exit code `0`).

| Name | Description |
| ---- | --------- |
| `description` | A description for that event. |
| `if` | One or more conditions (as JavaScript code) that defines if event is available or not, similar to  [[values\|values#code-]]. |
| `isFor` | A list of one or more (host)names that event is for. |
| `name` | The name of the event. |
| `once` | Execute once or not. Default: `(false)` |
| `options` | Options / data for the execution. |
| `platforms` | One or more platform names the event is for. s. [process.platform](https://nodejs.org/api/process.html#process_process_platform)
| `sortOrder` | An optional number or object to sort the elements. If this value is an object, it is searched for a property that contains the name of the current machine, by using its value as sort value. Default: `0` |
| `script`<sup>*</sup> | The path to the script to execute. |
| `state` | The initial value for the state. |

<sup>* supports [[placeholders|values]]</sup>
