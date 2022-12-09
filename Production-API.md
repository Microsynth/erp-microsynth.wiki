# API Draft 
## Login 
/api/method/microsynth.microsynth.utils.login() POST

### Parameters 
```
{
    "usr": "production@example.com",
    "pwd": "*****"
}
``` 

### Response
```
{
	"message": {
		"data": {
			"user": "production@example.com",
			"session_ip": "127.0.0.1",
			"last_updated": "2022-09-06 10:16:09.599418",
			"session_expiry": "06:00:00",
			"full_name": "Production",
			"user_type": "System User",
			"device": "desktop",
			"session_country": null
		},
		"user": "production@example.com",
		"sid": "7a0c1b67db7cb3e1b00da8a0189e8a307d7cb7539ab0c42ee60963dc"
	},
	"home_page": "/desk",
	"full_name": "Production"
}
```
### Note
* Keep the sid for later requests

## Oligo Status Changed
/api/method/microsynth.microsynth.production.oligo_status_changed() POST
### Parameters 
```
{
    "sid": "<session id>",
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
#### Status
* `Open`
* `Completed`
* `Canceled`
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
    "sid": "<session id>",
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
    "sid": "<session id>",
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
    "sid": "<session id>",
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
## Print delivery label
print_delivery_label() GET
### Parameters
```
{
    "sid": "<session id>",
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

## Oligo Order packaged with Delivery Note
oligo_delivery_packaged() POST
### Parameters 
```
{
    "sid": "<session id>",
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

## Oligo Order packaged with Web Order ID
oligo_order_packaged() POST
### Parameters 
```
{
    "sid": "<session id>",
    "web_order_id": "3633214"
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