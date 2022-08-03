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

Field         | Type   | Remarks                 | Mandatory
--------------|--------|-------------------------|-------------
customer_name | string | customer name           | yes
customer_id   | string | customerID              | yes
tax_id (or vat_nr) | string | Customer Tax ID (UID)          | -
siret | string | SIRET ID                        | -
person_id | string | Person ID                   | yes
first_name | string | Contact first name | -
last_name | string | Contact last name | -
email | string | Contact email | -
email_cc | string | Contact email cc (additional email) | -
phone_number | string | Contact phone | -
institute | string | Contact institute | -
institute_key | string | Institute key | -
department | string | Contact department | -
group_leader | string | Group leader | -
salutation | string | Contact salutation | -
title | string | Contact title | -
room | string | Contact room | -
adr_type | string | "INV" for invoice address  | -
address_line1 | string | Address line 1          | yes
address_line2 | string | Address line 2          | -
pincode | string | Address postal code | -
city | string | Address city | -
country | string | Address country (either code like ch or full name) | -
currency | string | default currency, e.g. CHF         | -
invoicing_method | string | invoicing_method (e.g. "Post", "Email", default Email)         | -
electronic_invoice | int (1/0) | alternative to invoicing_method, 1: Email, 0: Post | -
sales_manager | string | sales manager, by user_name | -
receive_updates_per_email | string | "Mailing" > unsubscribed = 0 | -
punchout_buyer (or punchout_shop_id) | string | Customer punchout buyer | -
punchout_identifier | string | Customer punchout identifier | -
customer_address_id | string | Customer-specific address ID (on address) |-
newsletter_registration_state | string | Registration state (registered, unregistered, pending, bounced) | -
newsletter_registration_date | datetime (YYYY-MM-DD hh:mm) | newsletter registration date | -
invoice_email | string | Customer invoice email | -
default_company | string | Customer default company (e.g. BAL, GOE) | -