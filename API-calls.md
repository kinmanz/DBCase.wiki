
```
for any request for data if Data Base is unavailable you will get
status: 503 (SC_SERVICE_UNAVAILABLE)
JSON: db_failed
```
## API calls:
*****************

#### POST **/api/auth**
<p>
parameters: <b>login</b> and <b>password</b>
</p>

Server response: 

```
if login and password are correct 
status: 200 (OK)
JSON: authorized

if login or password absents
status: 400 (BAD_REQUEST)
JSON: unauthorized

if pair {login ,password} is incorrect 
status: 401 (UNAUTHORIZED)
JSON: unauthorized
```
If this API call succeed then owner of the session get right to make requests for data.
*****************
#### GET /api/db_is_alive

Server response: 

```
if Data Base is available
status: 200 (OK)
JSON: true

if Data Base is unavailable
status: 200 (OK)
JSON: false
```
That call can make even unauthorized user. 

*****************

#### GET /api/get/deal

+ /api/get/deal - get all deals
+ /api/get/deal?id=... where id is <b>deal_id</b> from DataBase
+ /api/get/deal?page_id=... you will get all deals from page with number <b>page_id</b> (there are 1000 deals on each page)
+ /api/get/deal?page_id=...&page_size=... the same as above, but you can define the number of deals on each page


Server response example (for call: http://localhost:8080/api/get/deal?page_id=102&page_size=3): 

```
[
    {
        "deal_id": 20304,
        "deal_time": "2017-07-28T17:06:30.632",
        "deal_counterparty_id": 701,
        "deal_instrument_id": 1004,
        "deal_type": "B",
        "deal_amount": "7870.00",
        "deal_quantity": 26
    },
    {
        "deal_id": 20305,
        "deal_time": "2017-07-28T17:06:30.632",
        "deal_counterparty_id": 702,
        "deal_instrument_id": 1010,
        "deal_type": "B",
        "deal_amount": "3823.93",
        "deal_quantity": 1
    },
    {
        "deal_id": 20306,
        "deal_time": "2017-07-28T17:06:30.632",
        "deal_counterparty_id": 705,
        "deal_instrument_id": 1005,
        "deal_type": "B",
        "deal_amount": "9752.43",
        "deal_quantity": 11
    }
]
```
If page doesn't exist you will get empty JSON list == []
*****************

#### GET /api/get/instrument

+ /api/get/instrument - get all instruments
+ /api/get/instrument?id=... where id is <b>instrument_id</b> from DataBase


Server response example (for call: http://localhost:8080/api/get/instrument): 

```
[ {
  "instrument_id" : 1001,
  "instrument_name" : "Astronomica"
}, {
  "instrument_id" : 1002,
  "instrument_name" : "Borealis"
}, {
  "instrument_id" : 1003,
  "instrument_name" : "Celestial"
}, {
  "instrument_id" : 1004,
  "instrument_name" : "Deuteronic"
}, {
  "instrument_id" : 1005,
  "instrument_name" : "Eclipse"
}, {
  "instrument_id" : 1006,
  "instrument_name" : "Floral"
}, {
  "instrument_id" : 1007,
  "instrument_name" : "Galactia"
}, {
  "instrument_id" : 1008,
  "instrument_name" : "Heliosphere"
}, {
  "instrument_id" : 1009,
  "instrument_name" : "Interstella"
}, {
  "instrument_id" : 1010,
  "instrument_name" : "Jupiter"
}, {
  "instrument_id" : 1011,
  "instrument_name" : "Koronis"
}, {
  "instrument_id" : 1012,
  "instrument_name" : "Lunatic"
} ]
```

*****************

