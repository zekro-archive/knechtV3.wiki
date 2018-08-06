You can use these API endpoints to manage your bots prefixes on zekro's Dev Discord completely automatically.

[**Here**](https://github.com/Dark-Devs/knechtAPI) you can find the repository of the API server.

---

# Endpoint Docs

> Parameters can be passed as URL quaries or as POST data in json format.

## Index
> https://zekro.de/api/knecht

Get information about endpoints and response codes.

### Parameters
*No parameters*

### Response
```json
{
    "endpoints": {
        "botlist": "https://zekro.de/api/knecht/userbots/list",
        "prefix_check": "https://zekro.de/api/knecht/userbots/prefixcheck[?prefix={prefix}]",
        "prefix_set": "https://zekro.de/api/knecht/userbots/prefixset[?prefix={prefix}][\u0026token={token}]"
    },
    "responsecodes": {
        "ERRAUTH": 2,
        "ERRINVALIDPREFIX": 3,
        "ERRMYSQL": 1,
        "ERRPARAMETERS": 4,
        "OK": 0
    }
}
```

## List Userbots
> https://zekro.de/api/knecht/userbots/list

Get a list with information about all registered user bots.

## Parameters
*No parameters*

## Response
```json
{
    "code": <responsecode>,
    "msg": "<response message>",
    "data" : [
        {
            "ownerid": "<owner id>",
            "botid": "<bot id>",
            "prefix": "<prefix>"
        }
    ]
}
```

## Check Prefix Availability
> https://zekro.de/api/knecht/userbots/prefixcheck

Check if a prefix is available for use.

## Parameters
| Parameter | Type | Optional | Description | Example |
|-----------|------|----------|-------------|---------|
| prefix    | `string` | false | Prefix to check | `"test!"` |

## Response
```json
{
    "code": <responsecode>,
    "msg": "<response message>",
    "data" : [
        {
            "ownerid": "<owner id>",
            "botid": "<bot id>",
            "prefix": "<prefix>"
        }
    ]
}
```

## Register Prefix
> https://zekro.de/api/knecht/userbots/prefixset

Register your bot prefix.  
For this, you need an authentication token, which you can get with the [**!apitoken**](https://github.com/zekroTJA/knechtV3/wiki/Commands#apitoken) command.

## Parameters
| Parameter | Type | Optional | Description | Example |
|-----------|------|----------|-------------|---------|
| prefix    | `string` | false | Prefix to check | `"test!"` |
| token     | `string` | false | Authentication token | `"9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08"`

## Response
```json
{
    "code": <responsecode>,
    "msg": "<response message>",
    "data" : [
        {
            "ownerid": "<owner id>",
            "botid": "<bot id>",
            "prefix": "<prefix>"
        }
    ]
}
```

# Error Resonse

## Error Codes

| Code | Name | Description |
|------|------|-------------|
| `0`  | OK   | No errors   |
| `1`  | ERRMYSQL | An error trown by an exception connecting to the MySql database, accessing data or executing SQL queries |
| `2`  | ERRAUTH | Usage of wrong or unexistent access token |
| `3`  | ERRINVALIDPREFIX | The entered prefix is used by another bot or it is a single-character prefix, which are reserved for staff and super bots only |
| `4`  | ERRPARAMETERS | Invalid ammount or name of required parameters |

## Error Response

```json
{
    "code": <errorcode>,
    "msg": "<Error Message>",
    "data": <"" or null>
}
```