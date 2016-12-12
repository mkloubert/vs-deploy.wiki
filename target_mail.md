[[Home]] >> [[Targets|Home#targets]] >> mail

# Mail (SMTP)

Deploys to a ZIP file and sends it as attachment by mail via SMTP.

| Name | Description |
| ---- | --------- |
| `from` | The optional email address of the sender. |
| `host` | The host address of the server. Default: `127.0.0.1` |
| `ignoreTLS` | Ignore TLS or not. Default: `(false)` |
| `password` | Password |
| `port` | The TCP port of the server. Default: `25`, `465`, `587` (based on the security settings) |
| `rejectUnauthorized` | s. [tls module](https://nodejs.org/api/tls.html). Default: `(true)` |
| `requireTLS` | Requires TLS or not. Default: `(false)` |
| `secure` | Use secure connection or not. Default: `(true)` |
| `to` | The optional initial list of target email addresses. |
| `user` | Username |


