## Get unused labels
`microsynth.microsynth.webshop.get_unused_labels` **GET**
### Parameters
```
{
    "contacts": [ "215856", "237365" ],
    "items": [ "6030", "6031" ]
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
                "status": "unused",
                "registered": true,
                "contact": "215856",
                "registered_to": "215856"
            },
            {
                "item": "6030",
                "barcode": "MY00043",
                "status": "unused",
                "registered": true,
                "contact": "215856",
                "registered_to": "237365"
            }
        ]
    }
}
```

### Behavior ERP
* Return only Sequencing Labels with status `unused`
* Only List Sequencing Labels that are either unregistered and have a matching contact or 
  Sequencing Labels that are registered to a contact in the list.
* Exclude Sequencing Labels that are registered to a Contact not provided in the list
* This inculdes unregistered labels, that were previously not shown!

### Note for Webshop
* query might take some time...

### Note for ERP
* might require an index on Sequencing Label.contact to improve performance

## Get Label Status
`microsynth.microsynth.webshop.register_labels` **GET**
### Parameters
```
{
    "labels": [
        {
            "item": "6030",
            "barcode": "MY00043"
        },
        {
            "item": "6030",
            "barcode": "MY00047"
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
        "labels": [
            {
                "item": "6030",
                "barcode": "MY00042",
                "status": "unused",
                "registered": true,
                "contact": "215856",
                "registered_to": "215856"
            },
            {
                "item": "6030",
                "barcode": "MY00043",
                "status": "unused",
                "registered": true,
                "contact": "215856",
                "registered_to": "215856"
            }
        ]
    }
}
```

### Note
* Item of label is optional but recommended if available

### ERP Behavior
* check uniqueness of label: throw an error if multiple Labels with the barcode are found .

## Get registered label ranges
`microsynth.microsynth.webshop.get_registered_label_ranges` **GET**
### Parameters
```
{
    "contacts": [ "215856", "237365" ],
}
```
### Response
```
{
    "message": {
        "success": true,
        "message": "OK",
        "ranges": [
            {
                "registered_to": "215856",
                "item": "3000",
                "barcode_start_range": "4896301",
                "barcode_end_range": "4896350"
            },
            {
                "registered_to": "215856",
                "item": "6030",
                "barcode_start_range": "MY00001",
                "barcode_end_range": "MY00100"
            }
        ]
    }
}
```

### Behavior ERP
* Return only Sequencing Labels with status `unused`
* Only list Sequencing Labels that are registered to a contact in the list.


## Register labels
`microsynth.microsynth.webshop.register_labels` **POST**
### Parameters

#### Option 1
```
{
    "registered_to": "215856",
    "item": "3000",
    "barcode_start_range": "4896301",
    "barcode_end_range": "4896350"
}
```
#### Option 2 &rarr; likely not used by webshop
```
{
    "registered_to": "215856",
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
```
#### Option 3 &rarr; do not implement in ERP
```
{
    "labels": [
        {
            "item": "6030",
            "barcode": "MY00042",
            "status": "unused",
            "registered": true,
            "registered_to": "215856"
        },
        {
            "item": "6030",
            "barcode": "MY00043",
            "status": "unused",
            "registered": true,
            "registered_to": "215856"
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
        "labels": [
            {
                "item": "6030",
                "barcode": "MY00042",
                "status": "unused",
                "registered": true,
                "contact": "215856",
                "registered_to": "215856"
            },
            {
                "item": "6030",
                "barcode": "MY00043",
                "status": "unused",
                "registered": true,
                "contact": "215856",
                "registered_to": "215856"
            }
        ]
    }
}
```
### Behavior ERP
* Option 1 is favorerd
* Item Code is likely missing
* Status is unknown and must be checked by ERP
* Check label range
   * barcode_start_range must be smaller that barcode_end_range
   * barcode_start_range and barcode_end_range must be in the `Label Range` for the given Item
   * if not valid: throw an error and do not change anything
* Check labels
    * if `Sequencing Label.status` <> `unused`: throw an error
    * if `Sequencing Label.registered` or `Sequencing Label.registered_to` <> "": throw an error

### Important Note
* If a label was registered in the webshop, the information is not transfered to the ERP. Requires data migration of the registration.

## Unregister labels
`microsynth.microsynth.webshop.unregister_labels` **POST**
(only valid if `Sequencing Label.registered_to` matches with the specified webshop user/registered_to of the request)
### Parameters

#### Option 1 &rarr; favored
```
{
    "registered_to": "215856",
    "item": "3000",
    "barcode_start_range": "4896301",
    "barcode_end_range": "4896350"
}
```
#### Option 2
```
{
    "registered_to": "215856",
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
```
#### Option 3 &rarr; NOT AVAILABLE
* This option will not be implemented because the registered_to user cannot be validated in the ERP!
```
{
    "labels": [
        {
            "item": "6030",
            "barcode": "MY00042",
            "status": "unused",
            "registered": false,
            "registered_to": null
        },
        {
            "item": "6030",
            "barcode": "MY00043",
            "status": "unused",
            "registered": false,
            "registered_to": null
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
        "labels": [
            {
                "item": "6030",
                "barcode": "MY00042",
                "status": "unused",
                "registered": false,
                "contact": "215856",
                "registered_to": null
            },
            {
                "item": "6030",
                "barcode": "MY00043",
                "status": "unused",
                "registered": false,
                "contact": "215856",
                "registered_to": null
            }
        ]
    }
}
```

### Behavior ERP
* Check label range
   * barcode_start_range must be smaller that barcode_end_range
   * barcode_start_range and barcode_end_range must be in the `Label Range` for the given Item
   * if not valid: throw an error and do not change anything
* Check that the Sequencing Labels are actually registered to the given contact

## Set label status submitted
`microsynth.microsynth.webshop.set_label_submitted` **POST**
(only valid for status `unused` &rarr; `submitted`)

### Parameters
```
{
    "contact": "215856",
    "labels": [
        {
            "item": "6030",
            "barcode": "MY00042",
            "status": "submitted"
        },
        {
            "item": "6030",
            "barcode": "MY00043",
            "status": "submitted"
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
        "labels": [
            {
                "item": "6030",
                "barcode": "MY00042",
                "status": "submitted"
            },
            {
                "item": "6030",
                "barcode": "MY00043",
                "status": "submitted"
            }
        ]
    }
}
```

### Behavior ERP
* Check labels
    * if `Sequencing Label.status` <> `unused`: throw an error
    * if `Sequencing Label.registered` and `Sequencing Label.registered_to` <> contact of request: throw an error
* Do not change label status of any label if there is any label in the request with `Sequencing Label.status` <> `unused` or a Sequencing Label is missing in the ERP

### Note for webshop
* For registered labels, the webshop user that has registered the label must be provided as contact.

## Set label status unused
`microsynth.microsynth.webshop.set_label_unused` **POST**
(only valid for status `submitted` &rarr; `unused`)
### Parameters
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
### Behavior ERP
* Check that the Sequencing Labels are NOT used on Sales Order.samples of Sales Orders with DocStatus <= 1: otherwise throw an error
* Only if Sales Order.docstatus = 2: Labels can be reset
* Check labels
    * if `Sequencing Label.status` <> `unused`: throw an error
* The `Sequencing Label.sales_order` is the order from ordering the labels. Do not consider this entry.

### Important Note for Webshop
* Use this endpoint only if there was no Sales Order created in the ERP

## Cancel Order
`microsynth.microsynth.webshop.cancel_order` **POST**
### Reqest
```
{
    "sales_order": "SO-23001234",
    "web_order_id": 4127800
}
```

### Response
```
{
    "message": {
        "success": true,
        "message": "OK",
        "sales_order": "SO-23001234-1",
        "web_order_id": 4127800,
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

### Note for ERP
* The Sales Order might have been revisioned and has a different number

## Change Label Type
* There is often a warning from the webshop, that the label type was changed.
* How should the system behave?
* Cancel order and place a new one?

## Additional requirements
* ensure that registered labels can only be used by a contact of the webshop user group


## Webshop process
* User starts Mycoplasma page
* Webshop request labels with `get_unused_labels`
* Labels are shown in dropdown
* User enters unknown Label
* Unknown labels are collected and the Server checks the statsu with `get_label_status`
* Maybe error message
* Cart page
* Submit order: 
    1. Submit ERP Sales Order with `place_order`
    2. Server locks labels with `set_label_submitted`

* Webshop History
    * Button "Status" in column "Status" 
    * check labels with `get_label_status` 
    * if all labels are in status `submitted` allow to cancel the order
    * Show dialog with order and a confirmation
    * Send `cancel_order` request
    
* Label Management
    * query label ranges with `get_registered_label_ranges`
    * join obtained ranges with ranges in the webshop database
