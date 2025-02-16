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
| Parameter | Type | Description | Always Present |
| code | Int | HTTP code (e.g. 200) | Yes |
| message | String | Result message | Yes |
| data.is_maintenance | Boolean | Indicates whether system is in maintenance mode | Yes |
| data.android | String | Current app version for android | Yes |
| data.ios | String | Current app version for ios | Yes |
| data.active_features | JSON | List of active features (e.g. add money, send money, instant transfer and so on) | Yes |
| data.app_contents | JSON | Provide info about mobile ui (e.g left menu, home, favourites, promotional banner and so on) and rules (e.g idle time, otp expired time, playstore app id) | Yes  |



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