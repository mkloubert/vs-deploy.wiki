[[Home]] >> [[Targets|Home#targets-]] >> sftp

# SFTP

Deploys to a SFTP server.

![Demo SFTP](https://raw.githubusercontent.com/mkloubert/vs-deploy/master/img/demo.gif)

```json
{
    "deploy": {
        "targets": [
            {
                "type": "sftp",
                "name": "My SFTP folder",
                "description": "A SFTP folder",

                "dir": "/my_package_files",
                "host": "localhost", "port": 22,
                "user": "tester", "password": "password",
                "hashes": ["0123456789abcdef0123456789abcdef01234567"],
                "hashAlgorithm": "sha1"
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `agent`<sup>*</sup> | Name or path to ssh-agent for ssh-agent-based user authentication. s. [ssh2 module](https://github.com/mscdex/ssh2#client-methods) |
| `agentForward` | Set to `(true)` to use OpenSSH agent forwarding (`auth-agent@openssh.com`) for the life of the connection. `agent` property must also be set to use this feature. Default: `(false)` |
| `checkBeforeDeploy` | Check for newer files before a deployment starts or not.  Default: `(false)` |
| `dir` | The remote directory on the server. Default: `/` |
| `hashAlgorithm` | The algorithm to use to verify the fingerprint of a host. Default: `md5` |
| `hashes` | The optional list of one or more fingerprints, that are used to verify the host. If not defined any host will be accepted. |
| `host` | The host address of the server. Default: `127.0.0.1` |
| `modes` | An octal value that defines the [chmod](https://en.wikipedia.org/wiki/Chmod) access permission value for the targets files on server. This can also be an object: The properties are [regular expressions](https://en.wikipedia.org/wiki/Regular_expression) that checks the target file path and if matching, the value of a matching property will be used as access value (s. [Modes for specific files](#modes-for-specific-files)). |
| `password` | Password |
| `port` | The TCP port of the server. Default: `22` |
| `privateKey` | The path to the private key file, if authentification should be done via SSH key. |
| `privateKeyPassphrase` | The passphrase for the key file, if needed. |
| `readyTimeout` | How long (in milliseconds) to wait for the SSH handshake to complete. Default `20000` |
| `transformer`<sup>*</sup> | The path to the script that [[transforms data|transform_data]] before it is send / after it has been downloaded. |
| `transformerOptions` | Optional data for the transformer script. |
| `tryKeyboard` | Try keyboard-interactive user authentication if primary user authentication method fails. Default: `(false)` |
| `user` | Username. Default: `anonymous` |
| `unix` | [[Settings|target_sftp#unix]] for Linux/UNIX based targets. |

<sup>* supports [[placeholders|values]]</sup>

## unix

Settings for Linux/UNIX based targets.

| Name | Description |
| ---- | --------- |
| `convertCRLF` | Convert CR+LF (`\r\n`) to LF (`\n`) in text files for target or not. Default: `(false)` |
| `encoding` | The encoding (like `ascii` or `utf8`) for the conversion to use (s. [Buffer.toString()](https://nodejs.org/api/buffer.html#buffer_buf_tostring_encoding_start_end) for more information). Default: `ascii` |

## Examples

### Using key file

```json
{
    "deploy": {
        "targets": [
            {
                "type": "sftp",
                "name": "My SFTP folder",
                "description": "SFTP target with key file",

                "dir": "/my_package_files",
                "host": "localhost",

                "user": "mkloubert",
                "privateKey": "/.ssh/id_rsa"
            }
        ]
    }
}
```

### Modes for specific files

```json
{
    "deploy": {
        "targets": [
            {
                "type": "sftp",
                "name": "My SFTP folder",

                "dir": "/my_package_files",
                "host": "localhost",

                "user": "tester", "password": "P@ssword123!",

                "modes": {
                    "(\\.html)$": 777,
                    "(\\.php)$": 666,
                }
            }
        ]
    }
}
```
