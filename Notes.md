# Goals

Item key, parameters and output format should match [reference implementation](https://git.zabbix.com/projects/ZBX/repos/zabbix/commits/7144b1f5265bc26d662d5c4d84bba75d59c79df0) of native Zabbix item (see [ZBXNEXT-5931](https://support.zabbix.com/browse/ZBXNEXT-5931)/[ZBXNEXT-6708](https://support.zabbix.com/browse/ZBXNEXT-6708) and [documentation](https://www.zabbix.com/documentation/current/manual/config/items/itemtypes/zabbix_agent/zabbix_agent2?s[]=web.certificate.get)). This will allow easier migration between Zabbix agent2 and this module (in both directions) and template reuse.

## Parameters

1. hostname
2. port
3. domain

## Output format

```json
{
  "x509": {
    "version": <number>,
    "serial_number": "<string>",
    "signature_algorithm": "<string>",
    "issuer": "<string>",
    "not_before": {
      "value": "<string>",
      "timestamp": <number>
    },
    "not_after": {
      "value": "<string>",
      "timestamp": <number>
    },
    "subject": "<string>",
    "public_key_algorithm": "<string>",
    "alternative_names": [
      "<string>",
      ...
    ]
  },
  "result": {
    "value": "invalid|valid|valid-but-self-signed",
    "message": "<string>"
  },
  "sha1_fingerprint": "<string>",
  "sha256_fingerprint": "<string>"
}
```

## Testing

A collection of websites with misconfigured certificates: https://badssl.com