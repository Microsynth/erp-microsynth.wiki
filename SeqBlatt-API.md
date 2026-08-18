## Get unused EasyRun label ranges
`microsynth.microsynth.api.seqblatt.get_unused_easy_run_label_ranges` **GET**

### Parameters
* None

### Response
```
{
    "message": {
        "sucess": true,
        "message": "OK",
        "internal_message": null,
        "ranges": [
            {
                "contact": "215856",
                "registered": false,
                "registered_to": null,
                "item": "3050",
                "barcode_start_range": "642601",
                "barcode_end_range": "642700",
                "sales_order": "SO-GOE-26007741",
                "web_order_id": 4722438
            },
            {
                "contact": "215856",
                "registered": true,
                "registered_to": "215856",
                "item": "3050",
                "barcode_start_range": "642701",
                "barcode_end_range": "642800",
                "sales_order": "SO-GOE-26007741",
                "web_order_id": 4722438
            },
            {
                "contact": "215856",
                "registered": true,
                "registered_to": "237365",
                "item": "3050",
                "barcode_start_range": "642801",
                "barcode_end_range": "642900",
                "sales_order": "SO-GOE-26007741",
                "web_order_id": 4722438
            }
        ]
    }
}
```

### Notes
* Returns the label ranges of all unused EasyRun labels (item 3050)
* the contact is the person who ordered the labels
* the `sales_order` and `web_order_id` fiels are intended for backwards compatibility in SeqBlatt. 
  Once the *.ORD files for label orders are retired, these fields should be removed.

## Get shipping address
`microsynth.microsynth.api.seqblatt.get_shipping_addresses` **GET**

### Parameters
```
{
    "webshop_accounts": [ "215856", "215856" ]
}
```

### Response
```
{
    "message": {
        "sucess": true,
        "message": "OK",
        "internal_message": null,
        "account_addresses": [
            {
                "webshop_account": "215856",
                "customer_name": "Microsynth AG",
                "first_name": "Rolf",
                "last_name": "Suter",
                "salutation": "Mr.",
                "title": "",
                "full_name": "Rolf Suter",
                "institute": "Test Institute",
                "department": "IT Applications",
                "room": "My office :-P",
                "address_line1": "Schützenstrasse 15",
                "address_line2": "",
                "city": "Balgach",
                "pincode": "9436",
                "city_pincode_line": "9436 Balgach",
                "country": "Switzerland",
                "email": "rolf.suter@mail.com",
                "email_cc": [
                    "rolf.suter@secondmail.com",
                    "rolf.suter@thirdmail.com"
                ],
                "shipping_address_lines": [
                    "Microsynth AG",
                    "Test Institute",
                    "Rolf Suter",
                    "IT Applications",
                    "My office :-P",
                    "Schützenstrasse 15",
                    "9436 Balgach",
                    "Switzerland"
                ]
            }
        ]
    }
}
```

### Note
* Accepts a list of webshop accounts (person IDs)
* Looks up the Webshop Address and return the default shipping address

## Fetch labels by barcodes
`microsynth.microsynth.api.seqblatt.fetch_labels` **GET**

### Parameters
```
{
    "barcodes": [ "10123", "MY00043" ]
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
                "item": "3100",
                "barcode": "10123",
                "status": "unused",
                "registered": false,
                "contact": null,
                "registered_to": null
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