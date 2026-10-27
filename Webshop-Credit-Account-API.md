## Get credit accounts
`microsynth.microsynth.api.webshop.credit_account.get_credit_accounts`     **GET**
### Parameters
```
{
    "webshop_account": "215856",
    "workgroup_members": [ "215856", "240123" ]
}
```

### Response
```
{
    "message": {
        "success": true,
        "message": "OK",
        "credit_accounts": [
            {
                "account_id": "Account-000001",
                "name": "my oligo pot",
                "description": "for cloning oligos",
                "webshop_account": "215856",
                "status": "Active",
                "company": "Microsynth AG",
                "customer": "801234",
                "expiry_date": null,
                "balance": "100.00",
                "forecast_balance": "92.50",
                "currency": "CHF",
                "product_types": [
                    "Oligos"
                ],
                "product_types_locked": true
            },
            {
                "account_id": "Account-000002",
                "name": "Sequencing",
                "description": "",
                "status": "Disabled",
                "company": "Microsynth Seqlab GmbH",
                "expiry_date": "2025-09-18",
                "balance": "500.00",
                "forecast_balance": "92.50",
                "currency": "CHF",
                "product_types": [
                    "Sequencing",
                    "Labels"
                ]
            }
        ]
    }
}
```

### Notes
* return all accounts for the webshop_account and workgroup_members
* `status` options:
    * `Active`
    * `Frozen`      (can be set by the Webshop user)
    * `Disabled`
* ERP should validate state changes received from the webshop: changing `Disabled` is not allowed
* The `forcast_balance` is the balance minus open sales orders
    * Sales Orders
        * query account in Sales Order.credit_accounts list
        * per_billed = 0
        * doc_status = 1
        * status <> "closed"
    * if multiple credit_accounts on Sales Order: devide open amount by number of credit accounts
* `expiry_date` can be null
* check in webshop.place_order if the contact that places the order belongs to the customer of the credit account

## Create credit account
`microsynth.microsynth.api.webshop.credit_account.create_credit_account`     **POST**

### Parameters
```
{
    "webshop_account": "215856",
    "name": "MyOligoCreditAccount",
    "description": "for standard oligos",
    "company": "Microsynth AG",
    "product_types": ["Oligos"]
}
```

### Response
```
{
    "message": {
        "success": true,
        "message": "OK",
        "credit_account": {
            "account_id": "Account-000003",
            "name": "MyOligoCreditAccount",
            "description": "for standard oligos",
            "status": "Active",
            "company": "Microsynth AG",
            "expiry_date": null,
            "balance": "0.00",
            "forecast_balance": "0.00",
            "currency": "CHF",
            "product_types": [
                "Oligos"
            ]
        }
    }
}
```

### Notes
* `description` can be null


## Update credit account
`microsynth.microsynth.api.webshop.credit_account.update_credit_account`     **POST**

### Parameters
```
{
    "credit_account": {
        "account_id": "Account-000003",
        "name": "MyChangedName",
        "description": "some changed description",
        "product_types": ["Oligos"]
    }
}
```

### Response
```
{
    "message": {
        "success": true,
        "message": "OK",
        "credit_account": {
            "account_id": "Account-000003",
            "name": "MyChangedName",
            "description": "some changed description",
            "status": "Active",
            "company": "Microsynth AG",
            "expiry_date": null,
            "balance": "0.00",
            "forecast_balance": "0.00",
            "currency": "CHF",
            "product_types": [
                "Oligos"
            ]
        }
    }
}
```

### Notes
* `company`, `customer`, `currency` cannot be changed &rarr; ERP must check that the company is not changed if it is included in the request
* restrictions might not be changed if the credit account is locked for editing by the webshop
* Webshop: Changes are allowed only for the owner of the account and the Workgroup Administrator


## Disable credit account
`microsynth.microsynth.api.webshop.credit_account.disable_credit_account`     **POST**

### Parameters
```
{
    "account_id": "Account-000003"
}
```

### Response
```
{
    "message": {
        "success": true,
        "message": "OK",
        "credit_account": {
            "account_id": "Account-000003",
            "name": "MyChangedName",
            "description": "some changed description",
            "status": "Disabled",
            "company": "Microsynth AG",
            "expiry_date": null,
            "balance": "0.00",
            "forecast_balance": "0.00",
            "currency": "CHF",
            "product_types": [
                "Oligos"
            ]
        }
    }
}
```

### Notes
* Webshop: Disabling is only allowed for the owner of the account and the Workgroup Administrator
* ERP: Validate that the balance is 0.00

## Get transactions
`microsynth.microsynth.api.webshop.credit_account.get_transactions`        **GET**

### Parameters
```
{
    "account_id": "Account-000003"
}
```

### Response
```
{
    "message": {
        "success": true,
        "message": "OK",
        "credit_account": {
            "account_id": "Account-000003",
            "name": "MyChangedName",
            "description": "some changed description",
            "status": "Disabled",
            "company": "Microsynth AG",
            "expiry_date": null,
            "balance": "0.00",
            "forecast_balance": "0.00",
            "currency": "CHF",
            "product_types": [
                "Oligos"
            ]
        },
        "transactions": [
            {
                "idx": 2,
                "date": "2025-09-22",
                "type": "Credit Note",
                "reference": "SI-BAL-24041065",
                "status": "Paid",
                "web_order_id": "4478414",
                "currency": "CHF",
                "amount": "-10.00",
                "balance": "100.00",
                "product_type": "Oligos",
                "po_no": ""
            },
            {
                "idx": 1,
                "date": "2025-09-22",
                "type": "",
                "reference": "",
                "status": "Paid",
                "web_order_id": "4478415",
                "currency": "CHF",
                "amount": "-10.00",
                "balance": "90.00",
                "product_type": "Oligos",
                "po_no": ""
            },
            {
                "idx": 0,
                "date": "2025-01-01",
                "type": "Deposit",
                "reference": "",
                "status": "Unpaid",
                "web_order_id": "4478410",
                "currency": "CHF",
                "amount": "100.00",
                "balance": "100.00",
                "product_type": null,
                "po_no": ""
            }
        ]
    }
}
```

### Notes
* sort transactions by date descending
* type:
    * Deposit Sales Invoice:    Deposit
    * Deposit Credit Note:      Deposit Return  
    * Allocation Sales Invoice: Charge/Debit/Withdrawel
    * Allocation Credit Note:   Return
* Field `idx`: sort order, 0-based, starting with the oldest document (idx=0)
    * Posting date, if the same date: consider creation date
    * Webshop: sort descending

## Download balance sheet PDF
`microsynth.microsynth.api.webshop.credit_account.get_balance_sheet_pdf`        **GET**

### Request
```
{
    "account_id": "Account-000003"
}
```

### Response
```
{
    "message": {
        "success": true,
        "file": {
            "file_name": "file_name",
            "content_base64": "encoded_pdf",
            "mime_type": "application/pdf"
        },
        "message": "OK"
    }
}
```

## Create a Sales Invoice to fill up a credit account

`microsynth.microsynth.api.webshop.credit_account.create_deposit_invoice`                **POST**

### Request
```
{
    "webshop_account": "215856",
    "account_id": "CA-000003",
    "amount": "1000.00",
    "currency": "CHF",
    "description": "Cloning Primers",
    "company": "Microsynth AG",
    "customer": "801234",
    "customer_order_number": "123456789"
}
```

### Response
```
{
    "message": {
        "success": true
        "message": "OK",
        "reference": "SI-BAL-250001234"
    }    
}
```

### Note
* Create a Sales Invoice to deposit customer credits
* Company, Currency and Customer are pulled from the Credit Account an transmitted over the API for validation
* Credits will be available as soon as the payment of the Sales Invoice is received
* ERP validates that the company, customer and currency matches the account currency
* The description will be used to name the item. if not set (null) the standard text "Primers and Sequencing" will be shown on the Sales Invoice

## Open Points
* Include the customer in the Credit Account DTO?