## Get unused labels
`microsynth.microsynth.webshop.get_unused_labels` **GET**
### Parameters
```
{
    "contacts": [ "215856", "237365" ]
}
```
### Response
```
{
    "message": {
        "success": true,
        "message": "OK",
        "labels": [
            {
                "item": "6030",
                "barcode": "MY00042",
                "status": "unused"
            },
            {
                "item": "6030",
                "barcode": "MY00043",
                "status": "unused"
            }
        ]
    }
}
```

## Register labels
### Request
### Response
```
{
    "message": {
        "success": true,
        "message": "OK",
        "labels": [
            {
                "item": "6030",
                "barcode": "MY00042",
                "status": "unused"
            },
            {
                "item": "6030",
                "barcode": "MY00043",
                "status": "unused"
            }
        ]
    }
}
```

## Unregister labels
(only valid if `Sequencing Label.Contact` matches)
### Request
### Response
```
{
    "message": {
        "success": true,
        "message": "OK",
        "labels": [
            {
                "item": "6030",
                "barcode": "MY00042",
                "status": "unused"
            },
            {
                "item": "6030",
                "barcode": "MY00043",
                "status": "unused"
            }
        ]
    }
}
```

## Set label status submitted
(only valid for status `unused` &rarr; `submitted`)
### Request
### Response
```
{
    "message": {
        "success": true,
        "message": "OK",
        "labels": [
            {
                "item": "6030",
                "barcode": "MY00042",
                "status": "unused"
            },
            {
                "item": "6030",
                "barcode": "MY00043",
                "status": "unused"
            }
        ]
    }
}
```

## Set label status unused
(only valid for status `submitted` &rarr; `unused`)
### Request
### Response
```
{
    "message": {
        "success": true,
        "message": "OK",
        "labels": [
            {
                "item": "6030",
                "barcode": "MY00042",
                "status": "unused"
            },
            {
                "item": "6030",
                "barcode": "MY00043",
                "status": "unused"
            }
        ]
    }
}
```

## Change Label Type
* There is often a warning from the webshop, that the label type was changed.
* How should the system behave?