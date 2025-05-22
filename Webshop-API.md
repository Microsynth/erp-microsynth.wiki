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
* ~~Keep the sid for later requests~~
* The sid is stored in the cookies and not required for later requests. It can be obmitted in the subsequent requests

## General format
### Request
```
{
    "client": "webshop",
    "myProperty": "myValue"
}
```
### Response
```
{
    "message": {
        "success": true,
        "message": "human-readable output; can be null in success cases",
        "myProperty": "myValue"
    }
}
```

Note: _message.message_ will contain a human-readable output; can be _null_ in success cases

## Register user
microsynth.microsynth.webshop.register_user POST
### Parameters
```
{
    "user_data": {
        "customer": {
            "name": "840004",
            "customer_name": "del_company",
            "customer_approved": 0,
            "invoicing_method": "Email/Post",
            "tax_id": null,
            "siret": null,
            "invoice_to": "840004",
            "punchout_shop_id": 6,
            "punchout_shop": "UNI-ZUR"
        },
        "contact": {
            "name": "240013",
            "first_name": "del_first_name",
            "last_name": "del_last_name",
            "address": "240013",
            "email": "del@mail.com",
            "email_cc": "2nd_del@mail.com",
            "phone_number": "0123654",
            "institute": "del_institute",
            "department": "del_department",
            "group_leader": null,
            "salutation": null,
            "title": null,
            "room": "del_room",
            "receive_updates_per_email": 0,
            "punchout_identifier": "my_punchout_id",
            "newsletter_registration_state": "unknown",
            "newsletter_registration_date": "0001-01-01T00:00:00",
            "source": "Webshop"
        },
        "invoice_contact": {
            "name": "840004",
            "first_name": "-",
            "last_name": null,
            "address": "840004",
            "email": "inv@mail.com",
            "phone_number": "0123654",
            "institute": "inv_institute",
            "department": "inv_department",
            "group_leader": null,
            "salutation": null,
            "title": null,
            "room": "inv_room",
            "source": "Webshop"            
        },
        "addresses": [
            {
                "name": "240013",
                "customer_address_id": null,
                "address_type": "Shipping",
                "overwrite_company": null,
                "address_line1": "del_street",
                "address_line2": null,
                "pincode": "del-0123",
                "city": "del_town",
                "country": "Switzerland",
                "is_shipping_address": 1,
                "is_primary_address": 0,
                "source": "Webshop"
            },
            {
                "name": "840004",
                "customer_address_id": null,
                "address_type": "Billing",
                "overwrite_company": null,
                "address_line1": "inv_street",
                "address_line2": null,
                "pincode": "inv-4567",
                "city": "inv_town",
                "country": "Switzerland",
                "email": null,
                "is_shipping_address": 0,
                "is_primary_address": 1,
                "source": "Webshop"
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

## Create/update customer
microsynth.microsynth.webshop.create_update_customer POST
### Important Note
* This endpoint is deprecated and will be removed soon
### Parameters 
```
{
    "customer_data": {
        "customer_name": "Kunde",
        "customer_id": "123456",
        "tax_id": "CHE-123.456.789",
        "person_id": "654321",
        "first_name": "Peter",
        "last_name": "Mustermann",
        "email": "info@example.com",
        "institute": "Adv. Sciences",
        "department": "Operations",
        "address_line1": "Bahnhofstrasse 12",
        "pincode": "8400",
        "city": "Winterthur",
        "country": "ch"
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

## Update customer
microsynth.microsynth.webshop.update_customer POST
### Parameters 
```
{
    "customer": {
        "customer_id": "123456",
        "customer_name": "Company Name",
        "tax_id": "CHE-123.456.789",
        "siret": "732 829 320 00074",
        "invoicing_method": "Email/Post"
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


## Create/update contact
microsynth.microsynth.webshop.create_update_contact POST
### Parameters
```
{
    "contact": {
        "person_id": "242082",
        "salutation": "Mr.",
        "title": "Prof.",
        "first_name": "John",
        "last_name": "Doe",
        "email": "john.doe@microsynth.ch",
        "email_cc": "john.doe@othermail.com",
        "phone_number": "+41 79 123 45 67",
        "institute": "myInstitute",
        "department": "myDepartment",
        "institute_key": "myInstituteKey",
        "room": "myRoom",
        "group_leader": "me",
        "address": "215856",
        "receive_updates_per_email": "Mailing",
        "punchout_identifier": "myPunchoutIdentifier",
        "newsletter_registration_state": "pending",
        "newsletter_registration_date": "2023-01-05T00:04:32.657",
        "newsletter_unregistration_date": "06.01.2023 10:50:42",
        "source": "Webshop",
        "has_webshop_account": true
    }
}
```
#### Note
Both datetime formats work, the iso format and the 'conventional' format. See request.
### Response
```
{
    "message": {
        "success": true,
        "message": "OK"
    }
}
```

## Create/update address
microsynth.microsynth.webshop.create_update_address POST
### Parameters 
```
{
    "address": {
        "person_id": "222213",
        "customer_id": "8003",
        "address_line1": "Bahnhofstrasse 12",
        "pincode": "8400",
        "city": "Winterthur",
        "country": "ch",
        "source": "Webshop"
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

## Get user details
microsynth.microsynth.webshop.get_user_details GET
### Parameters 
```
{
    "person_id": "<person_id>"
}
```

### Response
#### OK
```
{
    "message": {
        "success": true,
        "message": "OK",
        "details": {
            "contact": {
                (...)
            },
            "customer": {
                (...)
            },
            "addresses": [{
                (...)
            }],
            "invoice_contact": {
                (...)
            }
        }
    }
}
```
#### Error
```
{
    "message": {
        "success": false,
        "message": "No customer linked"
    }
}
```

## Get customer details
microsynth.microsynth.webshop.get_customer_details GET
### Parameters 
```
{
    "customer_id": "<customer_id>"
}
```

### Response
#### OK
```
{
    "message": {
        "success": true,
        "message": "OK",
        "details": {
            "customer": {
                (...)
            },
            "invoice_contact": {
                (...)
            },
            "addresses": [{
                (...)
            }]
        }
    }
}
```
#### Error
```
{
    "message": {
        "success": false,
        "message": "Customer disabled"
    }
}
```

## Check if contact exists 
microsynth.microsynth.webshop.contact_exists GET
### Parameters 
```
{
    "contact": {
        "e-mail": "rolf.suter@microsynth.ch",
        "customer_id": "8003",
        "first_name": "Rolf",
        "last_name": "Suter",
        "department": "IT App",
        "institute": "myInstitute",
        "room": "myOffice"
    }
}
```

#### Note
* customer_id is mandatory
* e-mail or external_contact_id is mandatory (one can be `null`)

### Response
```
{
    "message": {
        "success": true,
        "message": "OK",
        "contacts": [
            {
                "contact_id": "215856",
                "customer_id": "8003"
            }
        ]
    }
}
```

## Check if address exists
microsynth.microsynth.webshop.address_exists GET
### Parameters 
```
{
    "address": {
        "address_line1": "Bahnhofstrasse 15",
        "pincode": "8400",
        "city": "Winterthur"
    }
}
```

address_line2 is an optional parameter

### Response
```
{
    "message": {
        "success": true,
        "message": "OK",
        "addresses": [
            {
                "person_id": "654321",
                "customer_id": "123456"
            }
        ]
    }
}
```

## Request Quote 
microsynth.microsynth.webshop.request_quote() POST
### Parameters 
```
{
    "content": {
        "customer": "K-1234",
        "customer_request": "Scale 0.5 um",
        "contact": "<pers_id>",
        "delivery_address": "<pers_id>",
        "invoice_address": "<pers_id>",
        "warnings": "No items for HPLC in GEN Scale",
        "oligos": [
            {
                "name": "oligo1",
                "oligo_web_id": "84554",
                "items": [
                    {
                        "item_code": "0010",
                        "qty": 19
                    },
                    {
                        "item_code": "0207",
                        "qty": 1
                    }
                ]
            }
        ],
        "items": [
            {
                "item_code": "1102",
                "qty": 1
            }
        ],
    }
}
```

### Response
```
{
    "message": {
        "success": true,
        "message": "OK",
        "reference": "QTN-00012"
    }
}
```

## Get Quotations for Customer
microsynth.microsynth.webshop.get_quotations() GET
### Parameters
```
{
    "customer": "K-1234"
}
```
### Response
```
{
    "message": {
        "success": true,
        "message": "OK",
        "quotations": [
            {
                "reference": "QTN-00012",
                "net_amount": 12000,
                "currency": "CHF",
                "date": "2022-04-05",
                "customer_request": "Scale 0.5 um"
            }
        ]
    }
}
```

## Get Quotations with Items for Contact
microsynth.microsynth.webshop.get_contact_quotations() GET
### Parameters
```
{
    "Contact": "215856"
}
```
### Response
```
{
    "message": {
        "success": true,
        "message": "OK",
        "quotations": [
            {
                "name": "QTN-2300029",
                "quotation_type": "Labels",
                "currency": "CHF",
                "net_total": 15300.0,
                "transaction_date": "2023-01-06",
                "customer_request": null,
                "item_code": "3000",
                "description": "Economy Run Labels",
                "qty": 1000.0,
                "rate": 10.5
            },
            {
                "name": "QTN-2300029",
                "quotation_type": "Labels",
                "currency": "CHF",
                "net_total": 15300.0,
                "transaction_date": "2023-01-06",
                "customer_request": null,
                "item_code": "3100",
                "description": "Economy Run Plus Plate Labels",
                "qty": 10.0,
                "rate": 480.0
            }
        ]
    }
}
```

## Get Quote details
microsynth.microsynth.webshop.get_quotation_detail() GET
### Parameters
```
{
    "reference": "QTN-00012"
}
```
### Response
```
{
    "message": {
        "success": true,
        "message": "OK",
        "quotation": {
            "customer": "K-1234",
            "oligos": [
                {
                    "name": "oligo1",
                    "oligo_web_id": "84554",
                    "items": [
                    {
                        "item_code": "0010",
                        "qty": 19
                    },
                    {
                        "item_code": "0207",
                        "qty": 1
                    }
                ]
            }
        ],
        "items": [
            {
                "item_code": "1102",
                "qty": 1
            }
        ],
        "customer_request": "Scale 0.5 um",
        "contact": "<pers_id>",
        "delivery_address": "<pers_id>",
        "invoice_address": "<pers_id>"
    }
}
```

## Get Item Prices
microsynth.microsynth.webshop.get_item_prices() GET
### Parameters
```
{
    "content": {
        "customer": "K-1234",
        "items": [
            {
                "item_code": "0010",
                "qty": 100
            },
            {
                "item_code": "0207",
                "qty": 5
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
        "message": "OK",
        "currency": "CHF",
        "item_prices": [
            {
                "item_code": "0010",
                "qty": 100,
                "rate": 0.35,
                "description": "DNA Nucleotide, Genomics Scale"
            },
            {
                "item_code": "0207",
                "qty": 5,
                "rate": 20,
                "description": "RP-HPLC Purification, 0.04/0.2 µmol Scale"
            }
        ],
        "tax_rate": 7.7
    }
}
```

## Get Shipping Items
microsynth.microsynth.webshop.get_shipping_items() GET
### Parameters
Note_ optional either **customer_id** or **country** possible
```
{
    "customer_id": "K-1234",
}
```
### Response
```
{
    "message": {
        "success": true,
        "message": "OK",
        "currency": "EUR",
        "shipping_items": [
            {
                "item": "1007",
                "item_name": "DHL ",
                "qty": 1.0,
                "rate": 10.0,
                "threshold": 100.0
            },
            {
                "item": "1002",
                "item_name": "Express Delivery",
                "qty": 1.0,
                "rate": 15.0,
                "threshold": 50.0
            }
        ]
    }
}
```

## Get Shipping Items for a Contact
microsynth.microsynth.webshop.get_contact_shipping_items() GET
### Parameters
```
{
    "contact": "238938"
}
```

### Response
```
{
    "message": {
        "success": true,
        "message": "OK",
        "currency": "EUR",
        "shipping_items": [
            {
                "item": "1106",
                "item_name": "German Post Standard",
                "qty": 1.0,
                "rate": 3.0,
                "threshold": 20.0,
                "preferred_express": 0
            },
            {
                "item": "1108",
                "item_name": "Courier Service (with Tracking)",
                "qty": 1.0,
                "rate": 10.7,
                "threshold": 1500.0,
                "preferred_express": 1
            }
        ]
    }
}
```


## Place Order
microsynth.microsynth.webshop.place_order() POST
### Parameters
Note: use in the items (shipping items) the "rate" attribute to set the actual shipping rate (fallback is item price of shipping item)

```
{
    "content": {
        "customer": "K-1234",
        "customer_request": "please fast",
        "contact": "<Contact Name/Person ID>",
        "company": "<manufacturer: `Microsynth AG`, `Microsynth Seqlab GmbH`, `Microsynth Austria GmbH`, `Microsynth France SAS`>",
        "delivery_address": "<Address Name>",
        "invoice_contact": "<Contact Name/Person ID>",
        "invoice_address": "<Address Name>",
        "product_type": "<product_type: `Oligos`, `Sequencing`, `Labels`, `NGS`, `FLA`, `Material` or `Service`>",
        "is_punchout": 0,
        "web_order_id": "12345",
        "po_no": "OrderRequest_1234",
        "oligos": [
            {
                "name": "oligo1",
                "web_id": "84554",
                "substance_type": "O-Methyl-RNA",
                "sequence": "ACGTACGTACGTACT",
                "scale": "1.0 µmol",
                "purification": "Desalted",
                "phys_cond": "Dried",
                "data_sheet": "Type 7",
                "aliquots": "2 nmol",
                "items": [
                    {
                        "item_code": "0010",
                        "qty": 19
                    },
                    {
                        "item_code": "0207",
                        "qty": 1
                    }
                ]
            }
        ],
        "samples": [
            {
                "name": "sample1",
                "sample_web_id": "84554",
                "items": [
                    {
                        "item_code": "0010",
                        "qty": 1
                    },
                    {
                        "item_code": "0207",
                        "qty": 1
                    }
                ]
            }
        ],
        "items": [
            {
                "item_code": "1102",
                "qty": 1,
                "rate": 1.10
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
        "message": "OK",
        "reference": "OC-00012",
        "currency": "EUR",
        "net_amount": 230.00,
        "tax_amount": 46.00,
        "gross_amount": 276.00
    }
}
```

### Options
```
scale: '', 'Genomics', '0.04 µmol', '0.2 µmol', '1.0 µmol', '15 µmol'
purification: '', 'Desalted', 'HPLC + Dialysis', 'HPLC', 'PAGE', 'IEX-HPLC'
phys_cond: '', 'Dried', '100 nmol/ml'
data_sheet: '', 'Standard', 'Type 1', 'Type 2', 'Type 3', 'Type 4', 'Type 5', 'Type 6', 'Type 7'
aliquots: '', 'No', '2 nmol', '5 nmol'
```

## Update punchout details
microsynth.microsynth.webshop.update_punchout_details() POST
### Request
```
{
    "person_id": <person_id>,
    "punchout_shop": <punchout_shop>,
    "punchout_buyer": <punchout_buyer>,
    "punchout_identifier": <punchout_identifier>
}
```
#### Note
* `<punchout_shop>` should be filled with data from `Punchout.BuyerShops.ShortName`
### Response
```
{
    "message": {
        "success": true,
        "message": null
    }
}
```

## Update newsletter state
microsynth.microsynth.webshop.update_newsletter_state() POST
### Request
```
{
    "person_id": <person_id>,
    "newsletter_state": "registered"
}
```
### Response
```
{
    "message": {
        "success": true,
        "message": null
    }
}
```

## Update GPS data
microsynth.microsynth.webshop.update_address_gps() POST
### Request
```
{
    "person_id": <person_id>,
    "gps_lat": 47.4991723,
    "gps_long": 8.7291498
}
```
### Response
```
{
    "message": {
        "success": true,
        "message": null
    }
}
```

## Get companies
microsynth.microsynth.webshop.get_companies() GET
### Request
```
```
### Response
```
{
    "message": {
        "success": true,
        "message": "OK",
        "companies": [
            {
                "name": "libracore DEVELOP",
                "abbr": "LD",
                "country": "Schweiz"
            }
        ]
    }
}
```

## Create stripe payment record
microsynth.microsynth.webshop.create_payment() POST
### Request
```
{
    "sales_order": "SO-23001234",
    "stripe_reference": "09437520937450932745"
}
```
### Response
```
{
    "message": {
        "success": true,
        "message": "OK",
        "reference": "SI-2300567"
    }
}
```

## Get webshop addresses
microsynth.microsynth.webshop.get_webshop_addresses()   GET
### Request
```
{
    "webshop_account": "215856"
}
```
### Response
```
{
    "success": true,
    "message": "OK",
    "webshop_account": "215856",
    "webshop_addresses": [
        {
            "customer": {
                "name": "8003",
                "customer_name": "Microsynth AG",
                "tax_id": "CHE-107.542.107"
            },
            "contact": {
                "name": "215856",
                "first_name": "Rolf",
                "last_name": "Suter",
                "salutation": "Herr",
                "title": null,
                "institute": "Test Institute",
                "department": "IT Applications",
                "room": "My office",
                "group_leader": "me",
                "email": "rolf.suter@microsynth.ch",
                "email_cc": "rolf.suter@microsynth.ch",
                "phone": "+41 71 721 00 00",
                "status": "Passive",
                "source": null,
                "address": "215856",
                "customer": "8003"
            },
            "address": {
                "name": "215856",
                "address_type": "Shipping",
                "overwrite_company": null,
                "address_line1": "Schützenstrasse 15",
                "address_line2": null,
                "pincode": "9436",
                "city": "Balgach",
                "country": "Switzerland",
                "geo_lat": 47.4003661,
                "geo_long": 9.606526
            },
            "is_default_shipping": 1,
            "is_default_billing": 0
        },
        {
            "customer": {
                "name": "8003",
                "customer_name": "Microsynth AG",
                "tax_id": "CHE-107.542.107"
            },
            "contact": {
                "name": "71921",
                "first_name": "-",
                "last_name": null,
                "salutation": null,
                "title": null,
                "institute": null,
                "department": null,
                "room": null,
                "group_leader": null,
                "email": "d.schmidheini@microsynth.ch",
                "email_cc": "d.schmidheini@microsynth.ch",
                "phone": "+41 071 722 83 33",
                "status": "Passive",
                "source": null,
                "address": "71921",
                "customer": "8003"
            },
            "address": {
                "name": "71921",
                "address_type": "Billing",
                "overwrite_company": null,
                "address_line1": "Schützenstrasse 15",
                "address_line2": null,
                "pincode": "9436",
                "city": "Balgach",
                "country": "Switzerland",
                "geo_lat": 0.0,
                "geo_long": 0.0
            },
            "is_default_shipping": 0,
            "is_default_billing": 1
        }
    ]
}
```

## Create a webshop address
microsynth.microsynth.webshop.create_webshop_address()  POST
### Request
```
{
    "webshop_account": "215856",
    "webshop_address": {
        "customer": {
            "name": "8003",
            "customer_name": "Microsynth AG",
            "tax_id": "CHE-107.542.107"
        },
        "contact": {
            "name": "215856",
            "first_name": "Rolf",
            "last_name": "Suter",
            "salutation": "Herr",
            "title": null,
            "institute": "Test Institute",
            "department": "IT Applications",
            "room": "My office",
            "group_leader": "me",
            "email": "rolf.suter@microsynth.ch",
            "email_cc": "rolf.suter@microsynth.ch",
            "phone": "+41 71 721 00 00",
            "status": "Passive",
            "source": null,
            "address": "215856",
            "customer": "8003"
        },
        "address": {
            "name": "215856",
            "address_type": "Shipping",
            "overwrite_company": null,
            "address_line1": "Schützenstrasse 15",
            "address_line2": null,
            "pincode": "9436",
            "city": "Balgach",
            "country": "Switzerland",
            "geo_lat": 47.4003661,
            "geo_long": 9.606526
        },
        "is_default_shipping": 1,
        "is_default_billing": 0
    }
}
```
### Response
```
{
    "success": true,
    "message": "OK",
    "webshop_account": "215856",
        "webshop_addresses": [ { "customer": { "name": "8003", "customer_name": "Microsynth AG", "tax_id": "CHE-107.542.107" }, "contact": { "name": "215856", "first_name": "Rolf", "last_name": "Suter", "salutation": "Herr", "title": null, "institute": "Test Institute", "department": "IT Applications", "room": "My office", "group_leader": "me", "email": "rolf.suter@microsynth.ch", "email_cc": "rolf.suter@microsynth.ch", "phone": "+41 71 721 00 00", "status": "Passive", "source": null, "address": "215856", "customer": "8003" }, "address": { "name": "215856", "address_type": "Shipping", "overwrite_company": null, "address_line1": "Schützenstrasse 15", "address_line2": null, "pincode": "9436", "city": "Balgach", "country": "Switzerland", "geo_lat": 47.4003661, "geo_long": 9.606526 }, "is_default_shipping": 1, "is_default_billing": 0 }, { "customer": { "name": "8003", "customer_name": "Microsynth AG", "tax_id": "CHE-107.542.107" }, "contact": { "name": "71921", "first_name": "-", "last_name": null, "salutation": null, "title": null, "institute": null, "department": null, "room": null, "group_leader": null, "email": "d.schmidheini@microsynth.ch", "email_cc": "d.schmidheini@microsynth.ch", "phone": "+41 071 722 83 33", "status": "Passive", "source": null, "address": "71921", "customer": "8003" }, "address": { "name": "71921", "address_type": "Billing", "overwrite_company": null, "address_line1": "Schützenstrasse 15", "address_line2": null, "pincode": "9436", "city": "Balgach", "country": "Switzerland", "geo_lat": 0.0, "geo_long": 0.0 }, "is_default_shipping": 0, "is_default_billing": 1 } ]
}
```

## Update a webshop address
microsynth.microsynth.webshop.update_webshop_address()  POST
### Request
```
{
    "webshop_account": "215856",
    "webshop_address": {
        "customer": {
            "name": "8003",
            "customer_name": "Microsynth AG",
            "tax_id": "CHE-107.542.107"
        },
        "contact": {
            "name": "215856",
            "first_name": "Rolf",
            "last_name": "Suter",
            "salutation": "Herr",
            "title": null,
            "institute": "Test Institute",
            "department": "IT Applications",
            "room": "My office :-X",
            "status": "Passive",
            "source": null,
            "email": "rolf.suter@microsynth.ch",
            "address": "215856",
            "customer": "8003"
        },
        "address": {
            "name": "215856",
            "address_type": "Shipping",
            "overwrite_company": null,
            "address_line1": "Schützenstrasse 15",
            "address_line2": null,
            "pincode": "9436",
            "city": "Balgach",
            "country": "Switzerland",
            "geo_lat": 47.4003661,
            "geo_long": 9.606526
        },
        "is_default_shipping": 1,
        "is_default_billing": 0
    }
}
```
### Response
```
{
    "success": true,
    "message": "OK",
    "webshop_account": "215856",
    "webshop_addresses": [ { "customer": { "name": "8003", "customer_name": "Microsynth AG", "tax_id": "CHE-107.542.107" }, "contact": { "name": "215856", "first_name": "Rolf", "last_name": "Suter", "salutation": "Herr", "title": null, "institute": "Test Institute", "department": "IT Applications", "room": "My office", "group_leader": "me", "email": "rolf.suter@microsynth.ch", "email_cc": "rolf.suter@microsynth.ch", "phone": "+41 71 721 00 00", "status": "Passive", "source": null, "address": "215856", "customer": "8003" }, "address": { "name": "215856", "address_type": "Shipping", "overwrite_company": null, "address_line1": "Schützenstrasse 15", "address_line2": null, "pincode": "9436", "city": "Balgach", "country": "Switzerland", "geo_lat": 47.4003661, "geo_long": 9.606526 }, "is_default_shipping": 1, "is_default_billing": 0 }, { "customer": { "name": "8003", "customer_name": "Microsynth AG", "tax_id": "CHE-107.542.107" }, "contact": { "name": "71921", "first_name": "-", "last_name": null, "salutation": null, "title": null, "institute": null, "department": null, "room": null, "group_leader": null, "email": "d.schmidheini@microsynth.ch", "email_cc": "d.schmidheini@microsynth.ch", "phone": "+41 071 722 83 33", "status": "Passive", "source": null, "address": "71921", "customer": "8003" }, "address": { "name": "71921", "address_type": "Billing", "overwrite_company": null, "address_line1": "Schützenstrasse 15", "address_line2": null, "pincode": "9436", "city": "Balgach", "country": "Switzerland", "geo_lat": 0.0, "geo_long": 0.0 }, "is_default_shipping": 0, "is_default_billing": 1 } ]
}
```

## Delete a webshop address
microsynth.microsynth.webshop.delete_webshop_address()  POST
### Request
```
{
    "webshop_account": "215856",
    "contact_id": "242424"
}
```
### Response
```
{
    "success": true,
    "message": "OK",
    "webshop_account": "215856",
        "webshop_addresses": [ { "customer": { "name": "8003", "customer_name": "Microsynth AG", "tax_id": "CHE-107.542.107" }, "contact": { "name": "215856", "first_name": "Rolf", "last_name": "Suter", "salutation": "Herr", "title": null, "institute": "Test Institute", "department": "IT Applications", "room": "My office", "group_leader": "me", "email": "rolf.suter@microsynth.ch", "email_cc": "rolf.suter@microsynth.ch", "phone": "+41 71 721 00 00", "status": "Passive", "source": null, "address": "215856", "customer": "8003" }, "address": { "name": "215856", "address_type": "Shipping", "overwrite_company": null, "address_line1": "Schützenstrasse 15", "address_line2": null, "pincode": "9436", "city": "Balgach", "country": "Switzerland", "geo_lat": 47.4003661, "geo_long": 9.606526 }, "is_default_shipping": 1, "is_default_billing": 0 }, { "customer": { "name": "8003", "customer_name": "Microsynth AG", "tax_id": "CHE-107.542.107" }, "contact": { "name": "71921", "first_name": "-", "last_name": null, "salutation": null, "title": null, "institute": null, "department": null, "room": null, "group_leader": null, "email": "d.schmidheini@microsynth.ch", "email_cc": "d.schmidheini@microsynth.ch", "phone": "+41 071 722 83 33", "status": "Passive", "source": null, "address": "71921", "customer": "8003" }, "address": { "name": "71921", "address_type": "Billing", "overwrite_company": null, "address_line1": "Schützenstrasse 15", "address_line2": null, "pincode": "9436", "city": "Balgach", "country": "Switzerland", "geo_lat": 0.0, "geo_long": 0.0 }, "is_default_shipping": 0, "is_default_billing": 1 } ]
}
```

## Get webshop account details for login
microsynth.microsynth.webshop.get_account_details()  GET
### Request
```
{
    "webshop_account": "215856"
}
```
### Response
```
{
    "message": {
        "success": true,
        "message": "OK",
        "webshop_account": "215856",
        "account_settings": {
            "group_leader": "me",
            "institute_key": "Ch_bal_01",
            "invoicing_method": "Intercompany"
        },
        "shipping_items": {
            "success": true,
            "message": "OK",
            "currency": "CHF",
            "shipping_items": [
                {
                    "item": "1130",
                    "item_name": "Internal Delivery",
                    "qty": 1.0,
                    "rate": 0.0,
                    "threshold": 0.0,
                    "preferred_express": 1
                }
            ]
        },
        "webshop_addresses": [
            {
                "customer": {
                    "name": "8003",
                    "customer_name": "Microsynth AG",
                    "tax_id": "CHE-107.542.107"
                },
                "contact": {
                    "name": "215856",
                    "first_name": "Rolf",
                    "last_name": "Suter",
                    "salutation": "Herr",
                    "title": null,
                    "institute": "Test Institute",
                    "department": "IT Applications",
                    "room": "My office :-X",
                    "email": "rolf.suter@microsynth.ch",
                    "email_cc": "rolf.suter@microsynth.ch",
                    "phone": "+41 71 726 15 51",
                    "status": "Passive",
                    "source": null,
                    "address": null,
                    "customer": "8003"
                },
                "address": null,
                "is_default_shipping": true,
                "is_default_billing": false
            },
            {
                "customer": {
                    "name": "8003",
                    "customer_name": "Microsynth AG",
                    "tax_id": "CHE-107.542.107"
                },
                "contact": {
                    "name": "71921",
                    "first_name": "-",
                    "last_name": null,
                    "salutation": null,
                    "title": null,
                    "institute": null,
                    "department": null,
                    "room": null,
                    "email": "d.schmidheini@microsynth.ch",
                    "email_cc": "d.schmidheini@microsynth.ch",
                    "phone": "+41 071 722 83 33",
                    "status": "Passive",
                    "source": null,
                    "address": "71921",
                    "customer": "8003"
                },
                "address": {
                    "name": "71921",
                    "address_type": "Billing",
                    "overwrite_company": null,
                    "address_line1": "Schützenstrasse 15",
                    "address_line2": null,
                    "pincode": "9436",
                    "city": "Balgach",
                    "country": "Switzerland",
                    "geo_lat": 0.0,
                    "geo_long": null
                },
                "is_default_shipping": false,
                "is_default_billing": true
            }
        ],
        "webshop_services": [
            "EasyRun",
            "FullPlasmidSeq"
        ]
    }
}
```

## Update webshop account settings
microsynth.microsynth.webshop.update_account_settings()  POST
### Request
```
{
    "webshop_account": "215856",
    "account_settings": {
        "group_leader": "me",
        "institute_key": "Ch_bal_01",
        "invoicing_method": "Intercompany"
    }
}
```
### Response
```
{
    "message": {
        "success": true,
        "message": "OK",
        "webshop_account": "215856",
        "account_settings": {
            "group_leader": "me",
            "institute_key": "Ch_bal_01",
            "invoicing_method": "Intercompany"
        }
    }
}
```
### Notes
* Throws an exception, if the existing invoicing method or the new invoicing method is not 'Email' or 'Post'
* Throws an exception, if the institute_key should be changed