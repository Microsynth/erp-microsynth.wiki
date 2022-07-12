# API Draft 
## Change Oligo Status 
change_oligo_status() POST
### Parameters 
```
{
    "client": "oligo-production",
    "key": "********",
    "content": {
        "oligos": [
            {
                "oligo_web_id": "84554",
                "status": "Completed"
            },
            {
                "oligo_web_id": "84555",
                "status": "Canceled"
            }
        ]
    }
}
```

### Response
```
{
    "message": {
        "success": true,
        "message": "OK"
    }
}
```