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
        "internal_message": "error message with internal information; not to be shown to the customer.",
        "my_property": "my_value"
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

## Get Quotation details
microsynth.microsynth.webshop.get_quotation_details() GET
### Parameters
```
{
	"quotation": "QTN-2600001"
}
```

### Response
```
{
    "message": {
        "success": true,
        "message": "OK",
        "internal_message": "OK",
        "quotation": {
            "name": "QTN-2600001",
            "company": "Microsynth Seqlab GmbH",
            "customer": "35535567",
            "contact": "228195",
            "shipping_contact": "228195",
            "shipping_address": "228195",
            "shipping_address_lines": [
                "myCompany",
                "myself",
                "StreetWithoutName 42",
                "1234 myTown",
                "Switzerland"
            ],
            "billing_contact": "817319",
            "billing_address": "817319",
            "billing_address_lines": [
                "myCompany",
                "StreetWithoutName 42",
                "1234 myTown",
                "Switzerland"
            ],
            "special_production": true,
            "oligos": [
                {
                    "name": "myOligo_1",
                    "web_id": "3190119",
                    "status": "Offered",
                    "substance_type": "DNA",
                    "sequence": "TACGGCATCATCAGGCAGCAGGCGCAGCGAGCAG",
                    "scale": "Genomics",
                    "purification": "Desalted",
                    "physical_state": "Dried",
                    "data_sheet": "Standard",
                    "aliquots": "No",
                    "items": [
                        {
                            "item_code": "0010",
                            "item_name": "DNA Nucleotide, Genomics Scale ",
                            "qty": 34
                        }
                    ]
                },
                {
                    "name": "myOligo_2",
                    "web_id": "3190120",
                    "status": "Offered",
                    "substance_type": "DNA",
                    "sequence": "CCGAGTATGCGGCAGGACGCAGCAGGCAG",
                    "scale": "Genomics",
                    "purification": "Desalted",
                    "physical_state": "Dried",
                    "data_sheet": "Standard",
                    "aliquots": "No",
                    "items": [
                        {
                            "item_code": "0010",
                            "item_name": "DNA Nucleotide, Genomics Scale ",
                            "qty": 29
                        }
                    ]
                }
            ],
            "samples": [],
            "items": [
                {
                    "item_code": "0010",
                    "item_name": "DNA Nucleotide, Genomics Scale ",
                    "qty": 63,
                    "rate": 0.11
                },
                {
                    "item_code": "1165",
                    "item_name": "Express Courier Service Zone 1 (Next Day, with Tracking)",
                    "qty": 1,
                    "rate": 12
                }
            ],
            "currency": "EUR",
            "net_total": 60.06
        }
    }
}
```

## Get Quote details
microsynth.microsynth.webshop.get_quotation_detail() GET
### Note
This function is deprecated. Please use `microsynth.microsynth.webshop.get_quotation_details` instead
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
    "webshop_account": "215856",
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
        "credit_accounts": ["CA-00001", "CA-00002"],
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

## Download price list document
microsynth.microsynth.webshop.get_price_list_doc()  GET
### Request
```
{
    "contact": "215856"
}
```
### Response
```
{
	"message": {
		"success": true,
		"file": {
			"file_name": "Price_List_215856.pdf",
			"content_base64": "JVBERi0xLjMKMSAwIG9iago8PAovVHlwZSAvUGFnZXMKL0NvdW50IDExCi9LaWRzIFsgMyAwIFIgNCAwIFIgNSAwIFIgNiAwIFIgNyAwIFIgOCAwIFIgOSAwIFIgMTAgMCBSIDExIDAgUiAxMiAwIFIgMTMgMCBSIF0KPj4KZW5kb2JqCjIgMCBvYmoKPDwKL1Byb2R1Y2VyIChQeVBERjIpCj4+CmVuZG9iagozIDAgb2JqCjw8Ci9UeXBlIC9QYWdlCi9QYXJlbnQgMSAwIFIKL0NvbnRlbnRzIDE1IDAgUgovUmVzb3VyY2VzIDE2IDAgUgovQW5ub3RzIDM2IDAgUgovTWVkaWFCb3ggWyAwIDAgNTk1IDg0MiBdCj4+CmVuZG9iago0IDAgb2JqCjw8Ci9UeXBlIC9QYWdlCi9QYXJlbnQgMSAwIFIKL0NvbnRlbnRzIDM3IDAgUgovUmVzb3VyY2VzIDM4IDAgUgovQW5ub3RzIDM5IDAgUgovTWVkaWFCb3ggWyAwIDAgNTk1IDg0MiBdCj4+CmVuZG9iago1IDAgb2JqCjw8Ci9UeXBlIC9QYWdlCi9QYXJlbnQgMSAwIFIKL0NvbnRlbnRzIDQwIDAgUgovUmVzb3VyY2VzIDQxIDAgUgovQW5ub3RzIDQyIDAgUgovTWVkaWFCb3ggWyAwIDAgNTk1IDg0MiBdCj4+CmVuZG9iago2IDAgb2JqCjw8Ci9UeXBlIC9QYWdlCi9QYXJlbnQgMSAwIFIKL0NvbnRlbnRzIDQzIDAgUgovUmVzb3VyY2VzIDQ0IDAgUgovQW5ub3RzIDQ1IDAgUgovTWVkaWFCb3ggWyAwIDAgNTk1IDg0MiBdCj4+CmVuZG9iago3IDAgb2JqCjw8Ci9UeXBlIC9QYWdlCi9QYXJlbnQgMSAwIFIKL0NvbnRlbnRzIDQ2IDAgUgovUmVzb3VyY2VzIDQ3IDAgUgovQW5ub3RzIDUzIDAgUgovTWVkaWFCb3ggWyAwIDAgNTk1IDg0MiBdCj4+CmVuZG9iago4IDAgb2JqCjw8Ci9UeXBlIC9QYWdlCi9QYXJlbnQgMSAwIFIKL0NvbnRlbnRzIDU0IDAgUgovUmVzb3VyY2VzIDU1IDAgUgovQW5ub3RzIDU2IDAgUgovTWVkaWFCb3ggWyAwIDAgNTk1IDg0MiBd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LUlkZW50aXR5LVVDUyBkZWYKL0NNYXBUeXBlIDIgZGVmCjEgYmVnaW5jb2Rlc3BhY2VyYW5nZQo8MDAwMD4gPEZGRkY+CmVuZGNvZGVzcGFjZXJhbmdlCjIgYmVnaW5iZnJhbmdlCjwwMDAwPiA8MDAwMD4gPDAwMDA+CjwwMDAxPiA8MDAzRD4gWzwwMDQzPiA8MDA3NT4gPDAwNzM+IDwwMDc0PiA8MDA2Rj4gPDAwNkQ+IDwwMDY1PiA8MDA3Mj4gPDAwMjA+IDwwMDUwPiA8MDA2OT4gPDAwNjM+IDwwMDRDPiA8MDA1ND4gPDAwNjg+IDwwMDYxPiA8MDA2RT4gPDAwNDk+IDwwMDRFPiA8MDA0NT4gPDAwNTI+IDwwMDQxPiA8MDA0ND4gPDAwNDY+IDwwMDUzPiA8MDA3OT4gPDAwNkM+IDwwMDI4PiA8MDBCNT4gPDAwMjk+IDwwMDQ3PiA8MDAzMD4gPDAwMkU+IDwwMDM0PiA8MDAzMj4gPDAwMzE+IDwwMDM1PiA8RkIwMT4gPDAwNEQ+IDwwMDY0PiA8MDA0Mj4gPDAwMkQ+IDwwMDQ4PiA8MDA1Nz4gPDAwNEY+IDwwMDU5PiA8MDA2Mj4gPDAwNzE+IDwwMDc2PiA8MDAyNj4gPDAwNTE+IDwwMDU1PiA8MDA2Nz4gPDAwQUU+IDwwMDcwPiA8MDAzQT4gPDAwMkY+IDwwMDdBPiA8MDA3OD4gPDAwNjY+IDwwMDU2PiBdCmVuZGJmcmFuZ2UKZW5kY21hcApDTWFwTmFtZSBjdXJyZW50ZGljdCAvQ01hcCBkZWZpbmVyZXNvdXJjZSBwb3AKZW5kCmVuZAoKZW5kc3RyZWFtCmVuZG9iagoyNCAwIG9iago8PAovVHlwZSAvRm9udAovU3VidHlwZSAvVHlwZTAKL0Jhc2VGb250IC9OaW1idXNTYW5zLVJlZ3VsYXIKL0VuY29kaW5nIC9JZGVudGl0eS1ICi9EZXNjZW5kYW50Rm9udHMgWyAyNSAwIFIgXQovVG9Vbmljb2RlIDI4IDAgUgo+PgplbmRvYmoKMjUgMCBvYmoKPDwKL1R5cGUgL0ZvbnQKL1N1YnR5cGUgL0NJREZvbnRUeXBlMgovQmFzZUZvbnQgL05pbWJ1c1NhbnMtUmVndWxhcgovQ0lEU3lzdGVtSW5mbyA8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IDwwMDIwPiA8MDA0RT4gPDAwNjE+IDwwMDREPiA8MDA2OT4gPDAwNjM+IDwwMDc5PiA8MDA2RT4gPDAwNjg+IDwwMDQxPiA8MDA0Nz4gPDAwNDg+IDwwMDQ2PiA8MDA0OT4gPDAwNDQ+IDwwMDM4PiA8MDAzMD4gPDAwMzM+IDwwMDMxPiA8MDAzNT4gPDAwMkU+IDwwMDM5PiA8MDAzMj4gPDAwNTk+IDwwMDUzPiA8MDA2Qz4gPDAwNjc+IDwwMDRCPiA8MDA2ND4gPDAwNDU+IDwwMDc4PiA8MDA3MD4gPDAwNkI+IDwwMDQwPiA8MDA0Mj4gPDAwMjg+IDwwMDU0PiA8MDA2Mj4gPDAwMjk+IDwwMDUwPiA8MDA1Mj4gPDAwMkQ+IDwwMDRDPiA8MDAyNj4gPDAwNTg+IDwwMDRGPiA8MDAyNz4gPDAwMzY+IDwyMDIyPiA8MDBGQz4gPDAwN0E+IDwwMDM0PiA8MDA3Nz4gPDAwNTc+IDwyMTE2PiA8MDA1Nj4gPDAwM0E+IDwwMDM3PiA8MDA2Nj4gPDAwMkM+IDwwMDUxPiA8MDA0QT4gPDIwMTk+IDwwMDc2PiA8RkIwMT4gPDAzQkM+IDwwMDcxPiA8MDAzRT4gPDAwQUU+IDwwMDJGPiA8MjI2ND4gPEZCMDA+IDwwMEQ3PiA8MjAxMz4gPDAwNkE+IDxGQjAzPiBdCmVuZGJmcmFuZ2UKZW5kY21hcApDTWFwTmFtZSBjdXJyZW50ZGljdCAvQ01hcCBkZWZpbmVyZXNvdXJjZSBwb3AKZW5kCmVuZAoKZW5kc3RyZWFtCmVuZG9iagoyOSAwIG9iago8PAovVHlwZSAvRm9udAovU3VidHlwZSAvVHlwZTAKL0Jhc2VGb250IC9OaW1idXNTYW5zLUJvbGRJdGFsaWMKL0VuY29kaW5nIC9JZGVudGl0eS1ICi9EZXNjZW5kYW50Rm9udHMgWyAzMCAwIFIgXQovVG9Vbmljb2RlIDMzIDAgUgo+PgplbmRvYmoKMzAgMCBvYmoKPDwKL1R5cGUgL0ZvbnQKL1N1YnR5cGUgL0NJREZvbnRUeXBlMgovQmFzZUZvbnQgL05pbWJ1c1NhbnMtQm9sZEl0YWxpYwovQ0lEU3lzdGVtSW5mbyA8PAovUmVnaXN0cnkgKEFkb2JlKQovT3JkZXJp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IDw8Ci9QQ1NwIDE3IDAgUgovQ1NwIC9EZXZpY2VSR0IKL0NTcGcgL0RldmljZUdyYXkKPj4KL0V4dEdTdGF0ZSA8PAovR1NhIDE4IDAgUgo+PgovUGF0dGVybiA8PAo+PgovRm9udCA8PAovRjYgMTkgMCBSCi9GNyAyNCAwIFIKL0YzOCA0OCAwIFIKL0Y4IDI5IDAgUgo+PgovWE9iamVjdCA8PAovSW0xMiAzNCAwIFIKPj4KPj4KZW5kb2JqCjQ4IDAgb2JqCjw8Ci9UeXBlIC9Gb250Ci9TdWJ0eXBlIC9UeXBlMAovQmFzZUZvbnQgL05pbWJ1c1NhbnMtSXRhbGljCi9FbmNvZGluZyAvSWRlbnRpdHktSAovRGVzY2VuZGFudEZvbnRzIFsgNDkgMCBSIF0KL1RvVW5pY29kZSA1MiAwIFIKPj4KZW5kb2JqCjQ5IDAgb2JqCjw8Ci9UeXBlIC9Gb250Ci9TdWJ0eXBlIC9DSURGb250VHlwZTIKL0Jhc2VGb250IC9OaW1idXNTYW5zLUl0YWxpYwovQ0lEU3lzdGVtSW5mbyA8PAovUmVnaXN0cnkgKEFkb2JlKQovT3JkZXJpbmcgKElkZW50aXR5KQovU3VwcGxlbWVudCAwCj4+Ci9Gb250RGVzY3JpcHRvciA1MCAwIFIKL0NJRFRvR0lETWFwIC9JZGVudGl0eQovVyBbIDAgWyAyNzYgNjYyIDQ5NiA0OTYgMjc2IDI3NiA1NTIgMzMwIDU1MiA1NTIgMjc2IDU1MiBdIF0KPj4KZW5kb2JqCjUwIDAgb2JqCjw8Ci9UeXBlIC9Gb250RGVzY3JpcHRvcgovRm9udE5hbWUgL1FaREFBQStOaW1idXNTYW5zLUl0YWxpYwovRmxhZ3MgNAovRm9udEJCb3ggWyAtMTQ0IC0yODQgMTE1NCAxMDcwIF0KL0l0YWxpY0FuZ2xlIDAKL0FzY2VudCA5MDAKL0Rlc2NlbnQgLTI1MAovQ2FwSGVpZ2h0IDkwMAovU3RlbVYgNTAKL0ZvbnRGaWxlMiA1MSAwIFIKPj4KZW5kb2JqCjUxIDAgb2JqCjw8Ci9MZW5ndGgxIDIyNzYKL0ZpbHRlciAvRmxhdGVEZWNvZGUKL0xlbmd0aCAxNjcwCj4+CnN0cmVhbQp4nI1Ve0xb5xU/5z6NS6Cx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aW5rCi9SZWN0IFsgMTEzLjI1IDQzNi4yNSAyODUuNzUgNDQ2IF0KL0JvcmRlciBbIDAgMCAwIF0KL0EgPDwKL1R5cGUgL0FjdGlvbgovUyAvVVJJCi9VUkkgKGh0dHBzXDA3MlwwNTdcMDU3d3d3XDA1Nm1pY3Jvc3ludGhcMDU2Y29tXDA1N1Rlcm1zXDA1NWNoXDA1Nmh0bWwpCj4+Cj4+CmVuZG9iagp4cmVmCjAgNzMKMDAwMDAwMDAwMCA2NTUzNSBmIAowMDAwMDAwMDA5IDAwMDAwIG4gCjAwMDAwMDAxMzMgMDAwMDAgbiAKMDAwMDAwMDE3MyAwMDAwMCBuIAowMDAwMDAwMjk2IDAwMDAwIG4gCjAwMDAwMDA0MTkgMDAwMDAgbiAKMDAwMDAwMDU0MiAwMDAwMCBuIAowMDAwMDAwNjY1IDAwMDAwIG4gCjAwMDAwMDA3ODggMDAwMDAgbiAKMDAwMDAwMDkxMSAwMDAwMCBuIAowMDAwMDAxMDM0IDAwMDAwIG4gCjAwMDAwMDExNTggMDAwMDAgbiAKMDAwMDAwMTI4MiAwMDAwMCBuIAowMDAwMDAxNDA2IDAwMDAwIG4gCjAwMDAwMDE1MzAgMDAwMDAgbiAKMDAwMDAwMTU4MCAwMDAwMCBuIAowMDAwMDA1ODg2IDAwMDAwIG4gCjAwMDAwMDYwOTAgMDAwMDAgbiAKMDAwMDAwNjEzMCAwMDAwMCBuIAowMDAwMDA2MjIzIDAwMDAwIG4gCjAwMDAwMDYzNjggMDAwMDAgbiAKMDAwMDAwNjgzMyAwMDAwMCBuIAowMDAwMDA3MDM4IDAwMDAwIG4gCjAwMDAwMTI0MTYgMDAwMDAgbiAKMDAwMDAxMzI1OSAwMDAwMCBuIAowMDAwMDEzNDA3IDAwMDAwIG4gCjAwMDAwMTM5NjkgMDAwMDAgbiAKMDAwMDAxNDE3NyAwMDAwMCBuIAowMDAwMDIxMjIyIDAwMDAwIG4gCjAwMDAwMjIyMjYgMDAwMDAgbiAKMDAwMDAyMjM3NyAwMDAwMCBuIAowMDAwMDIyNzcyIDAwMDAwIG4gCjAwMDAwMjI5ODMgMDAwMDAgbiAKMDAwMDAyNzQ5NyAwMDAwMCBuIAowMDAwMDI4MjA3IDAwMDAwIG4gCjAwMDAwMzgxMzMgMDAwMDAgbiAKMDAwMDA0NjQzOCAwMDAwMCBuIAowMDAwMDQ2NDU4IDAwMDAwIG4gCjAwMDAwNTA3NjAgMDAwMDAgbiAKMDAwMDA1MDk1MyAwMDAwMCBuIAowMDAwMDUwOTczIDAwMDAwIG4gCjAwMDAwNTUxNjAgMDAwMDAgbiAKMDAwMDA1NTM2NCAwMDAwMCBuIAowMDAwMDU1Mzg0IDAwMDAwIG4gCjAwMDAwNTg4NjAgMDAwMDAgbiAKMDAwMDA1OTA2NCAwMDAwMCBuIAowMDAwMDU5MDg0IDAwMDAwIG4gCjAwMDAwNjI5NzcgMDAwMDAgbiAKMDAwMDA2MzE5MyAwMDAwMCBuIAowMDAwMDYzMzQwIDAwMDAwIG4gCjAwMDAwNjM2MDcgMDAwMDAgbiAKMDAwMDA2MzgxNCAwMDAwMCBuIAowMDAwMDY1NTcyIDAwMDAwIG4gCjAwMDAwNjYwNjUgMDAwMDAgbiAKMDAwMDA2NjA4NSAwMDAwMCBuIAowMDAwMDcwMDE4IDAwMDAwIG4gCjAwMDAwNzAyMjMgMDAwMDAgbiAKMDAwMDA3MDI0MyAwMDAwMCBuIAowMDAwMDc0MDA4IDAwMDAwIG4gCjAwMDAwNzQyMTIgMDAwMDAgbiAKMDAwMDA3NDIzMiAwMDAwMCBuIAowMDAwMDc3OTU3IDAwMDAwIG4gCjAwMDAwNzgxNjEgMDAwMDAgbiAKMDAwMDA3ODE4MSAwMDAwMCBuIAowMDAwMDgxNTk4IDAwMDAwIG4gCjAwMDAwODE4MTQgMDAwMDAgbiAKMDAwMDA4MTgzNCAwMDAwMCBuIAowMDAwMDg1MjAzIDAwMDAwIG4gCjAwMDAwODU0MDcgMDAwMDAgbiAKMDAwMDA4NTQyNyAwMDAwMCBuIAowMDAwMDg4ODMzIDAwMDAwIG4gCjAwMDAwODkwMzcgMDAwMDAgbiAKMDAwMDA4OTA2NCAwMDAwMCBuIAp0cmFpbGVyCjw8Ci9TaXplIDczCi9Sb290IDE0IDAgUgovSW5mbyAyIDAgUgo+PgpzdGFydHhyZWYKODkyNzAKJSVFT0YK",
			"mime_type": "application/pdf"
		},
		"message": "OK"
	}
}
```
### Notes
*