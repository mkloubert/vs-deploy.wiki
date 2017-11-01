[[Home]] >> [[Targets|Home#targets-]] >> sql

# SQL

Executes SQL scripts.

```json
{
    "deploy": {
        "targets": [
            {
                "type": "sql",
                "name": "My SQL server",
                "description": "My SQL target",
                
                "engine": "mysql",
                "options": {
                    "host": "mysql.example.com",
                    "user": "dbUser",
                    "password": "P@assword123!", 
                    "database": "myDatabase"
                }
            }
        ]
    }
}
```

| Name | Description |
| ---- | --------- |
| `encoding` | The text encoding of the SQL files. Default: `utf8` |
| `engine` | The [[engine\|target_sql#engine]] to use. Default: `mysql` |
| `options` | The [[options\|target_sql#options]] for the connection. |
| `sqlFilesOnly` | Use `.sql` files only or not. Default: `(true)` |
| `transformer`<sup>*</sup> | The path to the script that [[transforms data\|transform_data]] before it is executed. |
| `transformerOptions` | Optional data for the transformer script. |

<sup>* supports [[placeholders|values]]</sup>

## engine

| Name | Description |
| ---- | --------- |
| `mysql` | MySQL |
| `sql` | Microsoft SQL |

## options

### MySQL

| Name | Description |
| ---- | --------- |
| `database` | The database to connect to. |
| `host` | The host. Default: `127.0.0.1` |
| `port` | The TCP port. Default: `3306` |
| `password` | The password. |
| `rejectUnauthorized` | Reject untrusted SSL connections or not. |
| `user` | The username. Default: `root` |

### SQL (Microsoft SQL)

| Name | Description |
| ---- | --------- |
| `database` | The database to connect to. |
| `driver` | The driver to use (for more information s. [mssql](https://www.npmjs.com/package/mssql#general-same-for-all-drivers)). Default: `tedious` |
| `encrypt` | Encrypt the connection or not. Default: `(false)` |
| `host` | The host. Default: `127.0.0.1` |
| `port` | The TCP port. Default: `1433` |
| `password` | The password. |
| `user` | The username. Default: `sa` |
