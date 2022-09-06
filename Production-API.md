# API Draft 
## Oligo Status Changed
/api/method/microsynth.microsynth.production.oligo_status_changed() POST
### Parameters 
```
{
    "client": "oligo-production",
    "key": "********",
    "content": {
        "oligos": [
            {
                "oligo_web_id": "84554",
                "production_id": "4567763.2",
                "status": "Completed"
            },
            {
                "oligo_web_id": "84555",
                "production_id": "4567764",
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


## Count orders for packaging
count_orders_for_packaging() GET
destination codes are "CH", "EU", "ROW" (see Country:Export Code)

### Parameters
```
{
    "client": "oligo-production",
    "key": "********",
    "destination": "EU"
}
```

### Response
```
{
    "message": {
        "success": true,
        "message": "OK",
        "order_count": 42
    }
}
```

## Get next order for packaging
get_next_order_for_packaging() GET
### Parameters
```
{
    "client": "oligo-production",
    "key": "********",
    "destination": "EU"
}
```

### Response
```
{
    "message": {
        "success": true,
        "message": "OK",
        "orders": [
            {
                "web_order_id": 358762,
                "delivery_note": "DN-01234"
            }
        ]
    }
}
```

## Get orders for packaging
get_orders_for_packaging() GET
### Parameters
```
{
    "client": "oligo-production",
    "key": "********",
    "destination": "EU"
}
```

### Response
```
{
    "message": {
        "success": true,
        "message": "OK",
        "orders": [
            {
                "web_order_id": 358762,
                "delivery_note": "DN-01234"
            },
            {
                "web_order_id": 358763,
                "delivery_note": "DN-01234"
            }
        ]
    }
}
```

## Oligo Order packaged
oligo_order_packaged() POST
### Parameters 
```
{
    "client": "oligo-production",
    "key": "********",
    "delivery_note": "DN-01234"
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
