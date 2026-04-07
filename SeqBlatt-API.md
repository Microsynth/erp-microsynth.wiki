## Get shipping address
`microsynth.microsynth.seqblatt.get_shipping_addresses` **GET**

### Parameters
```
{
    "webshop_accounts": [ "215856", "215856" ]
}
```

### Response
{
```
{
    "message": {
        "sucess": true,
        "message": "OK",
        "internal_message": null,
        "account_addresses": [
            {
                "webshop_account": "215856",
                "first_name": "Rolf",
                "last_name": "Suter",
                "salutation": "Mr.",
                "title": null,
                "full_name": "Rolf Suter",
                "shipping_address_lines": [
                    "Microsynth AG",
                    "Rolf Suter",
                    "IT Applications",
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