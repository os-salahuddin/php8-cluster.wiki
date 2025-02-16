# Version

This API provides app version, maintenance status, and feature configuration

## Get Version
This route provides the current app information for Android and iOS, a list of active features, Firebase channels, and checks whether the system is in maintenance mode.

### Version Init Request

```
[GET] http://127.0.0.1:8282/api/v2/version
```

### Version Response Format


```JSON
{
    "code": 200,
    "messages": [],
    "data": {
        "is_maintenance": false,
        "maintenance_message": "",
        "android": "34",
        "ios": "44",
        "active_features": {
            "add_money": true,
            "send_money": true,
            "regular_transfer": true,
            "instant_transfer": true,
            "credit_card_payment": true,
            "request_money": true,
            "make_payment": true,
            "ecom_payment": true
        },
        "firebase_channels": [
            "dev2-personal",
            "dev2-all",
            "dev2-all-branch-all-user",
            "dev2-promotional"
        ],
        "app_contents": {
            "mobile": {
                "left_menu": {
                    "account_settings": "show",
                    "limit": "show",
                    "refer_a_friend": "show",
                    "app_settings": "show",
                    "contact_us": "show",
                    "logout": "show"
                },
                "home": {
                    "wallet_service": {
                        "add": {
                            "status": "active",
                            "type": {
                                "credit_card": "active",
                                "bank": "active",
                                "voucher": "inactive"
                            }
                        },
                        "send": {
                            "status": "active",
                            "type": []
                        },
                        "request": {
                            "status": "active",
                            "type": []
                        },
                        "cash_out": {
                            "status": "active",
                            "type": {
                                "agent": "inactive",
                                "bank": "active",
                                "mfs": "inactive"
                            }
                        }
                    },
                    "other_service": {
                        "mobile_recharge": "active",
                        "pay_bill": "active",
                        "share_trip": "active",
                        "offers": "active"
                    },
                    "favourites": "show",
                    "promotional_banner": "show",
                    "recommended_merchant": "show"
                }
            },
            "web": [],
            "rules": {
                "idle_time": 300,
                "otp_expired_time": 300,
                "appStore_app_id": null,
                "playStore_app_id": null
            }
        }
    }
}
```

### Version Response Format

|     |     |     |     |
| --- | --- | --- | --- |
| Parameter                                      | Type     | Description                                                                                       | Always Present |
| ---------------------------------------------- | -------- | ------------------------------------------------------------------------------------------------- | -------------- |
| code                                           | String   | Result code (e.g., SUCCESS)                                                                       | Yes            |
| message                                        | String   | Result message                                                                                   | Yes            |
| response.skipSelection                         | Boolean  | Indicates if the pax selection should be skipped, only applicable for manual void                | Yes            |
| response.automationType                        | Boolean  | Indicates if automation is supported                                                              | Yes            |
| response.partialPaxAutomation                  | Boolean  | Indicates if automated void is possible for partial passenger selection                          | Yes            |
| response.bookingCode                           | String   | Booking code                                                                                     | Yes            |
| response.reissueCode                           | String   | Reissue code (if applicable)                                                                      | No             |
| response.pendingModifications                  | Array    | List of pending modifications (empty if none)                                                     | Yes            |
| response.itinerary.providerCode                | String   | Provider code                                                                                   | Yes            |
| response.itinerary.sequenceCode                | String   | Sequence code                                                                                   | Yes            |
| response.itinerary.automationSupported         | Boolean  | Indicates if automation is supported for the itinerary (nullable)                                | No             |
| response.itinerary.isFromCache                | Boolean  | Indicates if the itinerary is retrieved from cache                                                | Yes            |
| response.itinerary.deal                        | Object   | Deal information (nullable)                                                                      | No             |
| response.itinerary.gatewayCurrency             | String   | Gateway currency                                                                                 | Yes            |
| response.itinerary.instantPurchase             | Boolean  | Indicates if instant purchase is available                                                        | Yes            |
| response.itinerary.isDomestic                 | Boolean  | Indicates if the itinerary is domestic                                                            | Yes            |
| response.itinerary.isRefundable               | Boolean  | Indicates if the itinerary is refundable                                                          | Yes            |
| response.itinerary.points.earn                 | Number   | Points earned (default 0)                                                                         | Yes            |
| response.itinerary.refundableMsg              | String   | Refundable message (empty string)                                                                  | Yes            |
| response.itinerary.totalDuration              | Number   | Total duration of the itinerary (minutes)                                                         | Yes            |
| response.itinerary.attachment                  | Boolean  | Indicates if attachment is available                                                              | Yes            |
| response.itinerary.attachmentMessage           | String   | Attachment message (nullable)                                                                     | No             |
| response.itinerary.departStartDate.date        | String   | Departure start date (YYYY-MM-DD)                                                                 | Yes            |
| response.itinerary.departStartDate.time        | String   | Departure start time (HH:MM:SS)                                                                   | Yes            |
| response.itinerary.departStartDate.timezone    | Number   | Departure start time zone offset (hours)                                                          | Yes            |
| response.itinerary.currency                    | String   | Currency code                                                                                   | Yes            |
| response.itinerary.displayPrice.discount       | Number   | Discount amount                                                                                  | Yes            |
| response.itinerary.displayPrice.perAdultBreakdown.currency | String | Currency code for adult fare breakdown                                                          | Yes            |
| response.itinerary.displayPrice.perAdultBreakdown.base | Number | Base fare for adult                                                                              | Yes            |
| response.itinerary.displayPrice.perAdultBreakdown.tax  | Number | Tax amount for adult                                                                              | Yes            |
| response.itinerary.displayPrice.perAdultBreakdown.total | Number | Total fare for adult                                                                             | Yes            |
| response.itinerary.displayPrice.perChildBreakdown.currency | String | Currency code for child fare breakdown (default 0)                                                | Yes            |
| response.itinerary.displayPrice.perChildBreakdown.base | Number | Base fare for child (default 0)                                                                   | Yes            |
| response.itinerary.displayPrice.perChildBreakdown.tax  | Number | Tax amount for child (default 0)                                                                  | Yes            |
| response.itinerary.displayPrice.perChildBreakdown.total | Number | Total fare for child (default 0)                                                                 | Yes            |
| response.itinerary.displayPrice.perInfantBreakdown.currency | String | Currency code for infant fare breakdown (default 0)                                               | Yes            |
| response.itinerary.displayPrice.perInfantBreakdown.base | Number | Base fare for infant (default 0)                                                                  | Yes            |
| response.itinerary.displayPrice.perInfantBreakdown.tax  | Number | Tax amount for infant (default 0)                                                                 | Yes            |
| response.itinerary.displayPrice.perInfantBreakdown.total | Number | Total fare for infant (default 0)                                                                | Yes            |
| response.itinerary.displayPrice.totalFare.currency | String  | Currency code for total fare                                                                     | Yes            |
| response.itinerary.displayPrice.totalFare.base | Number   | Base fare total                                                                                 | Yes            |
| response.itinerary.displayPrice.totalFare.tax  | Number   | Total tax amount                                                                                 | Yes            |
| response.itinerary.displayPrice.totalFare.advanceIncomeTax | Number | Advance income tax (default 0)                                                                   | Yes            |
| response.itinerary.displayPrice.totalFare.total | Number   | Total fare (including all pax)                                                                    | Yes            |
| response.itinerary.displayPrice.totalFare.promotionalAmount | Number | Total fare (including all pax) after applying discount                                          | Yes            |
| response.itinerary.displayPrice.miniRules      | Number   | Total fare (including all pax) after applying discount                                          | Yes            |
| response.itinerary.legs                         | Array    | List of flight legs                                                                               | Yes            |
| itinerary.legs[0].searchCode                   | String   | Unique search code for the leg                                                                   | Yes            |
| itinerary.legs[0].airlines.code                | String   | Airline code                                                                                     | Yes            |
| itinerary.legs[0].airlines.short               | String   | Short airline name                                                                               | Yes            |
| itinerary.legs[0].airlines.full                | String   | Full airline name                                                                                 | Yes            |
| itinerary.legs[0].airlines.logo                | String   | URL of airline logo (if available)                                                               | No             |
| itinerary.legs[0].origin.airport               | String   | Origin airport name                                                                               | Yes            |
| itinerary.legs[0].origin.city                  | String   | Origin city name                                                                                 | Yes            |
| itinerary.legs[0].origin.code                  | String   | Origin airport code                                                                               | Yes            |
| itinerary.legs[0].origin.country               | String   | Origin country code                                                                               | Yes            |
| itinerary.legs[0].destination.airport          | String   | Destination airport name                                                                          | Yes            |
| itinerary.legs[0].destination.city             | String   | Destination city name                                                                             | Yes            |
| itinerary.legs[0].destination.code             | String   | Destination airport code                                                                          | Yes            |
| itinerary.legs[0].destination.country          | String   | Destination country code                                                                          | Yes            |
| itinerary.legs[0].marketingAirline             | String   | Marketing airline code                                                                            | Yes            |
| itinerary.legs[0].operatedBy                  | String   | Airline operating the flight                                                                      | Yes            |
| itinerary.legs[0].stop                         | Number   | Number of layovers                                                                                | Yes            |
| itinerary.legs[0].isHiddenStopExist           | Boolean  | Indicates if hidden stopovers exist                                                               | Yes            |
| itinerary.legs[0].arrivalDateTime.date        | String   | Arrival date (YYYY-MM-DD)                                                                         | Yes            |
| itinerary.legs[0].arrivalDateTime.time        | String   | Arrival time (HH:MM:SS)                                                                           | Yes            |
| itinerary.legs[0].arrivalDateTime.timezone    | Number   | Arrival time zone offset (hours)                                                                  | Yes            |
| itinerary.legs[0].departureDateTime.date      | String   | Departure date (YYYY-MM-DD)                                                                       | Yes            |
| itinerary.legs[0].departureDateTime.time      | String   | Departure time (HH:MM:SS)                                                                         | Yes            |
| itinerary.legs[0].departureDateTime.timezone  | Number   | Departure time zone offset (hours)                                                                | Yes            |
| itinerary.legs[0].duration                     | Number   | Flight duration (minutes)                                                                         | Yes            |
| itinerary.legs[0].segments[0]                 | Object   | Details of the flight segment                                                                     | Yes            |
| itinerary.legs[0].segments[0].searchCode      | String   | Unique search code for the segment (same as leg search code)                                       | Yes            |
| itinerary.legs[0].segments[0].sequenceNumber  | Number   | Segment sequence number                                                                           | Yes            |
| itinerary.legs[0].segments[0].flightNumber    | String   | Flight number                                                                                   | Yes            |
| itinerary.legs[0].segments[0].marketingAirline | String   | Marketing airline code (same as leg)                                                              | Yes            |
| itinerary.legs[0].segments[0].operatedBy      | String   | Airline operating the flight (same as leg)                                                        | Yes            |
| itinerary.legs[0].segments[0].aircraft.code   | String   | Aircraft code                                                                                   | Yes            |
| itinerary.legs[0].segments[0].aircraft.model  | String   | Aircraft model                                                                                  | Yes            |
| itinerary.legs[0].segments[0].origin.airport  | String   | Origin airport name (same as leg)                                                                 | Yes            |
| itinerary.legs[0].segments[0].origin.city     | String   | Origin city name (same as leg)                                                                   




# SignUp - Verify whether MSSISDN already belongs to an user or not

### /api/v2/auth/signup/existence

### Request
 
 [POST] http://127.0.0.1:8282/api/v2/auth/signup/existence


Form Data
| Key     | Value Example  | Description                  |
|---------|--------------|------------------------------|
| `msisdn` | `1234567890` | The mobile number to check. |


Example Request Using cURL
```sh
curl -X POST "http://127.0.0.1:8282/api/v2/auth/signup/existence" \
     -H "Content-Type: application/x-www-form-urlencoded" \
     -d "msisdn=1234567890"
```

### Response

200
```JSON
{
    "code": 200,
    "messages": [
        "Sorry! The mobile number already in use."
    ],
    "data": {
        "status": "migrate",
        "kyc_status": 1
    }
}
```

200
```JSON
{
    "code": 200,
    "messages": [],
    "data": {
        "otp_expired_time": 2,
        "status": "not_exist"
    }
}
```

422
```JSON
{
    "code": 422,
    "messages": [
        "The mobile number format is invalid."
    ],
    "data": null,
    "error_title": null
}
```


# SignUp - OTP Verify

### /api/v2/auth/signup/verify-otp

### Request
 
 [POST] http://127.0.0.1:8282/api/v2/auth/signup/verify-otp


Form Data
| Key     | Value Example  | Description                  |
|---------|--------------|------------------------------|
| `mobile_number` | `8801784563942` | The mobile number to check. |
| `otp` | `123456` | otp. |


Example Request Using cURL
```sh
curl -X POST "http://127.0.0.1:8282/api/v2/auth/signup/existence" \
     -H "Content-Type: application/x-www-form-urlencoded" \
     -d "mobile_number=8801784563942" \
     -d "otp=123456"
```

### Response

200
```JSON
{
    "code": 200,
    "messages": [
        "Congratulations! Mobile number verification has been passed."
    ],
    "data": null
}
```

200
```JSON
{
    "code": 200,
    "messages": [],
    "data": {
        "otp_expired_time": 2,
        "status": "not_exist"
    }
}
```

422
```JSON
{
    "code": 422,
    "messages": [
        "The mobile number format is invalid."
    ],
    "data": null,
    "error_title": null
}
```

422
```JSON
{
    "code": 422,
    "messages": [
        "The otp must be 6 digits."
    ],
    "data": null,
    "error_title": null
}
```

422
```JSON
{
    "code": 422,
    "messages": [
        "Sorry! Incorrect OTP."
    ],
    "data": null
}
```

# SignUp - Store Firebase Mobile Number Verification Information

### /api/v2/auth/signup/firebase-auth-info

### Request
 
 [POST] http://127.0.0.1:8282/api/v2/auth/signup/firebase-auth-info


Form Data
| Key     | Value Example  | Description                  |
|---------|--------------|------------------------------|
| `mobile_number` | `8801784563942` | The mobile number to check. |
| `uid` | `a7f9b3c2-4d1e-11ee-b962-0242ac120002` | A long random text. |


Example Request Using cURL
```sh
curl -X POST "http://127.0.0.1:8282/api/v2/auth/signup/existence" \
     -H "Content-Type: application/x-www-form-urlencoded" \
     -d "mobile_number=8801784560010" \
     -d "uid=a7f9b3c2-4d1e-11ee-b962-0242ac120002"
```

### Response

200
```JSON
{
    "code": 200,
    "messages": [
        "Thank you for the information."
    ],
    "data": null
}
```

422
```JSON
{
    "code": 422,
    "messages": [
        "The mobile number format is invalid."
    ],
    "data": null,
    "error_title": null
}
```

# SignUp - Store Firebase Mobile Number Verification Information

### /api/v2/auth/signup/firebase-auth-info

### Request
 
 [POST] http://127.0.0.1:8282/api/v2/auth/signup/firebase-auth-info


Form Data
| Key     | Value Example  | Description                  |
|---------|--------------|------------------------------|
| `mobile_number` | `8801784563942` | The mobile number to check. |
| `uid` | `a7f9b3c2-4d1e-11ee-b962-0242ac120002` | A long random text. |


Example Request Using cURL
```sh
curl -X POST "http://127.0.0.1:8282/api/v2/auth/signup/existence" \
     -H "Content-Type: application/x-www-form-urlencoded" \
     -d "mobile_number=8801784560010" \
     -d "uid=a7f9b3c2-4d1e-11ee-b962-0242ac120002"
```

### Response

200
```JSON
{
    "code": 200,
    "messages": [
        "Thank you for the information."
    ],
    "data": null
}
```

422
```JSON
{
    "code": 422,
    "messages": [
        "The mobile number format is invalid."
    ],
    "data": null,
    "error_title": null
}
```

# SignUp - SignUp Accept T&C + SignUp Completion

### /api/v2/auth/signup/completion

### Request
 
 [POST] http://127.0.0.1:8282/api/v2/auth/signup/completion


Form Data
| Key     | Value Example  | Description                  |
|---------|--------------|------------------------------|
| `mobile_number` | `8801784563942` | The mobile number to check. |
| `accept` | `1` | accepted or not. |
| `otp` | `123456` | Sent Otp. |
| `pin` | `1235` | Pin. |
| `confirm_pin` | `1235` | Pin confirmation. |


Example Request Using cURL
```sh
curl -X POST "http://127.0.0.1:8282/api/v2/auth/signup/existence" \
     -H "Content-Type: application/x-www-form-urlencoded" \
     -d "mobile_number=8801784560010" \
     -d "accept=1"
     -d "otp=123456"
     -d "pin=1235"
     -d "confirm_pin=1235"
```

### Response

200
```JSON
{
    "code": 200,
    "messages": [
        "Congratulations! Welcome to ST Pay."
    ],
    "data": null
}
```

422
```JSON
{
    "code": 422,
    "messages": [
        "The mobile number has already been taken."
    ],
    "data": null,
    "error_title": null
}
```

422
```JSON
{
    "code": 422,
    "messages": [
        "Registration process failed."
    ],
    "data": null,
    "error_title": null
}
```

422
```JSON
{
    "code": 422,
    "messages": [
        "The accept field is required."
    ],
    "data": null,
    "error_title": null
}
```