The **customer_data** object is used in several interfaces to transfer "legacy" customer data.

# Structure
    customer_data = {
        "customer_name": "Kunde",
        "customer_id": "123456",
    }

# Attributes

Field | Type | Remarks
------|------|--------
customer_name | string | customer name
customer_id   | string | customerID
tax_id | string | Customer Tax ID (UID)
person_id | string | Person ID
first_name | string | Contact first name
last_name | string | Contact last name
email | string | Contact email
institute | string | Contact institute
department | string | Contact department
address_line1 | string | Address line 1
pincode | string | Address postal code
city | string | Address city
country | string | Address country (either code like ch or full name)