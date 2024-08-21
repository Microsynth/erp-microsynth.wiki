## Fetch Nonconformities
/api/method/microsynth.qms.doctype.qm_nonconformity.qm_nonconformity.fetch_nonconformities() GET

### Parameters
```
{
    "nonconformity_ids": [ "NC-240040", "NC-240042" ]
}
```

### Response
```
{
    "message": {
        "success": true,
        "message": "OK",
        "nonconformities": [
            {
                "name": "NC-240040",
                "title": "myNonconformity",
                "nc_type": "Deviation",
                "url": "https://erp.microsynth.local/desk#Form/QM%20Nonconformity/NC-240040",
                "date": "2024-08-21",
                "description": "something went wrong"
            },
            {
                "name": "NC-240042",
                "title": "mySecondNonconformity",
                "nc_type": "Deviation",
                "url": "https://erp.microsynth.local/desk#Form/QM%20Nonconformity/NC-240042",
                "date": "2024-08-21",
                "description": "something went wrong"
            }
        ]
    }
}
```
