## Issue Material
`microsynth.microsynth.api.stock.issue_material`               **POST**
### Request
```
{
    "company": "Microsynth AG",
    "user": "firstname.lastname@microsynth.ch",
    "items": [
        {
            "item_code": "P012345",
            "qty": 3,
            "warehouse": "Stores - BAL",
            "batch_no": null
        }
    ]
}
```
### Response
```
{
    "message": {
        "success": true,
        "message": "OK",
        "internal_message": ""
    }
}
```

## Get purchasing items
`microsynth.microsynth.stock.get_purchasing_items`         **GET**
### Request
```
```
### Response
```
{
    "message": {
        "success": true,
        "message": "OK",
        "internal_message": null,
        "items": [
            {
                "item_code": "t",
                "item_name": "t",
                "material_code": "t",
                "default_warehause": "Stores - BAL",
                "stock_uom": "Bottle",
                "pack_size": "0.1",
                "pack_uom": "g"
            }
        ]
    }
}
```