## Get unused labels
`microsynth.microsynth.api.webshop.label.get_unused_labels` **GET**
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
* Only List Sequencing Labels that are ~~either unregistered and have a matching contact or 
  Sequencing Labels that are~~ registered to a contact in the list.
* Exclude Sequencing Labels that are registered to a Contact not provided in the list
* This inculdes unregistered labels, that were previously not shown!

### Note for Webshop
* query might take some time...

### Note for ERP
* might require an index on Sequencing Label.contact to improve performance

## Get Label Status
`microsynth.microsynth.api.webshop.label.get_label_status` **GET**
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
                
    "success": true,
    "messages": [
        {
            "query": {
                "item": "6030",
                "barcode": "MY00043"
            },
            "label": null,
            "message": "Label 'MY00043' does not exist."
        },
        {
            "query": {
                "item": "6030",
                "barcode": "MY00047"
            },
            "label": {
                "item": "6030",
                "barcode": "MY00047",
                "status": "unused",
                "registered": true,
                "contact": "215856",
                "registered_to": "215856"
            },
            "message": "OK"
        },
        {
            "query": {
                "item": "6030",
                "barcode": "MY00049"
            },
            "label": {
                "item": "6030",
                "barcode": "MY00049",
                "status": "submitted",
                "registered": true,
                "contact": "215856",
                "registered_to": "215856"
            },
            "message": "OK"
        },
        {
            "query": {
                "item": "9999",
                "barcode": "MY00050"
            },
            "label": null,
            "message": "Label 'MY00050' does not exist."
        },
        {
            "query": {
                "item": null,
                "barcode": "MY00051"
            },
            "label": null,
            "message": "Label 'MY00051' does not exist."
        },
        {
            "query": {
                "item": "6030",
                "barcode": "MY00052"
            },
            "label": null,
            "message": "Label 'MY00052' is not valid. Please contact the Microsynth support."
        }
    ]
}
```

### Note
* Item of label is mandatory

### ERP Behavior
* check uniqueness of label. If there is more than 1 label:
    * Log an error
    * return message: `Label 'MY00052' is not valid. Please contact the Microsynth support.`
* In case of an exception:
    * log an error
    * return `{'success': False, 'messages': [{'query': None, 'label': None, 'message': err}]}`

## Get label ranges
`microsynth.microsynth.api.webshop.label.get_label_ranges` **GET**

### Parameters
* None

### Respones
```
{
    "message": {
        "success": true,
        "message": "OK",
        "ranges": [
            {
                "item": "3000",
                "prefix": null,
                "barcode_start_range": 90000001,
                "barcode_end_range": 99999999
            },
            {
                "item": "3200",
                "prefix": null,
                "barcode_start_range": 10000001,
                "barcode_end_range": 10500000
            },
            {
                "item": "3200",
                "prefix": null,
                "barcode_start_range": 10560001,
                "barcode_end_range": 19000000
            },
            {
                "item": "6030",
                "prefix": "MY",
                "barcode_start_range": 1,
                "barcode_end_range": 10000
            }
        ]
    }
}
```

### Behavior ERP
* Return the Label Range setting data
* Split `Label Range.range` into the individual ranges (separated by `,`) and return an entry for each range


## Get registered label ranges
`microsynth.microsynth.api.webshop.label.get_registered_label_ranges` **GET**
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
`microsynth.microsynth.api.webshop.label.register_labels` **POST**
### Parameters
```
{
    "registered_to": "215856",
    "item": "3000",
    "barcode_start_range": "4896301",
    "barcode_end_range": "4896350"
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
                "item": "3000",
                "barcode_start_range": "4896401",
                "barcode_end_range": "4896450"
            }
        ]
    }
}
```
### Behavior ERP
* Item Code is likely missing
* Status is unknown and must be checked by ERP (see below)
* Check label range
   * barcode_start_range must be smaller or equal than barcode_end_range
   * barcode_start_range and barcode_end_range must be in the `Label Range` for the given Item
   * if not valid: throw an error and do not change anything
* Check labels
    * if `Sequencing Label.status` <> `unused`: 
        * do not change the affected Sequencing Label
        * return a message "Some labels were not registered because they were already used."
        * Return label ranges, multiple if there were used labels in the requested range
    * if `Sequencing Label.registered` or `Sequencing Label.registered_to` <> "":
        * do not change the affected Sequencing Label
        * return a message "Some labels were not registered because they were already registered."
        * Return label ranges, multiple if there were registered labels in the requested range

### Important Note
* If a label was registered in the webshop, the information is not transfered to the ERP. Requires data migration of the registration.

## Unregister labels
`microsynth.microsynth.api.webshop.label.unregister_labels` **POST**
(only valid if `Sequencing Label.registered_to` matches with the specified webshop user/registered_to of the request)
### Parameters
```
{
    "registered_to": "215856",
    "item": "3000",
    "barcode_start_range": "4896301",
    "barcode_end_range": "4896350"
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

### Behavior ERP
* Check label range
   * barcode_start_range must be smaller than or equal barcode_end_range
   * barcode_start_range and barcode_end_range must be in the `Label Range` for the given Item
   * if not valid: throw an error and do not change anything
* Check that the Sequencing Labels are actually registered to the given contact

## Set label status submitted
`microsynth.microsynth.api.webshop.label.set_label_submitted` **POST**
(only valid for status `unused` &rarr; `submitted`)

### Parameters
```
{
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
        "success": false,
        "message": "There was at least one label that could not be set to status submitted. Please check the label messages.",
        "labels": [
            {
                "item": "6030",
                "barcode": "MY00042",
                "status": "submitted",
                "message": "OK"
            },
            {
                "item": "6030",
                "barcode": "MY00043",
                "status": "submitted",
                "message": "The label has not status unused in the ERP."
            }
        ]
    }
}
```

### Behavior ERP
* Check labels
    * if `Sequencing Label.status` <> `unused`: <del>throw an error</del> Skip this label and return a respective label message.
    * <del>if `Sequencing Label.registered` and `Sequencing Label.registered_to` <> contact of request: throw an error</del>
* <del>Do not change label status of any label if there is any label in the request with `Sequencing Label.status` <> `unused` or a Sequencing Label is missing in the ERP</del>
* Try to submit as many labels as possible, return `success: False` if at least one given label could not be submitted.

### Note for webshop
* <del>For registered labels, the webshop user that has registered the label must be provided as contact.</del>
* Write returned labels including their messages to logfile if `success: False`

## Set label status unused
`microsynth.microsynth.api.webshop.label.set_label_unused` **POST**
(only valid for status `submitted` &rarr; `unused`)
### Parameters
```
{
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
    * if `Sequencing Label.status` <> `submitted`: throw an error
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
* Unknown labels are collected and the Server checks the status with `get_label_status`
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
    * register and unregister with `register_labels` and `unregister_labels`, respectively.
