The **customer_data** object is used in several interfaces to transfer "legacy" customer data.

# Structure
    customer_data = {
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
adr_type | string | "INV" for invoice address, "
address_line1 | string | Address line 1
pincode | string | Address postal code
city | string | Address city
country | string | Address country (either code like ch or full name)