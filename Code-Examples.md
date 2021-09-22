Create Fee:

`curl --location --request POST 'https://ifcsandbox.openbankproject.com//obp/v4.0.0/banks/BANGANADERO/products/1200/fee' \
--header 'Content-Type: application/json' \
--header 'Authorization: DirectLogin token=eyJhbGciOiJIUzI1NiJ9.eyIiOiIifQ.s8vQEpoR0J4g585q4vg7oo3oGaNyw6JswJKzk4TxyQg' \
--header 'Cookie: JSESSIONID=uwrcnkrtpo06147sm0d4beb88' \
--data-raw '{
    "name": "ACCOUNT_MANAGEMENT_FEE",
    "is_active": true,
    "more_info": "for geneneric debit account",
    "value": {
        "currency": "COP",
        "amount": "10.12",
        "frequency": "MONTHLY",
        "type": ""
    }
}'`