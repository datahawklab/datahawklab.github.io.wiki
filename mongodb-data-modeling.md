**example relational data model:**

![image](https://github.com/datahawklab/datahawklab.github.io/assets/91769455/df433e94-98d6-4721-a72f-1c2ad3e8c3dc)

Modeling in Mongodb:

```json
{
    "_id": "5ad88534e3632e1a35a58d00",
    "customerID": 12345,
    "name": {
        "first": "John",
        "last": "Doe"
    },
    "address": [
        {
            "location": "work",
            "address": {
                "street": "16 Hatfields",
                "city": "London",
                "postal_code": "SE1 8DJ"
            },
            "country": "United Kingdom",
            "geo": {
                "type": "Point",
                "coord": [
                    51.5065752,
                    -0.109081
                ]
            }
        }
    ],
    "email": "john.doe@acme.com",`
    "phone": [
        {
            "location": "work",
            "number": "+44-1234567890"
        }
    ],
    "dob": "1977-04-01T05:00:00Z",
    "interests": [
        "devops",
        "data science"
    ],
    "annualSpend": 1292815.75
}
```

**NOT candidates for Embedding:**

A document is frequently read, but contains data that is
rarely accessed. Embedding this data only increases the
in-memory requirements

One part of a document is frequently updated and
constantly growing in size, while the remainder of the
document is relatively static

The combined document size would exceed MongoDB’s
16MB document limit

**Referencing **
ypically used when modeling many:many
relationships


