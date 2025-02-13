# Get The Mobile App Current Version for android and ios

### Endpoint /api/v2/version

### Request
 
 [GET] http://127.0.0.1:8282/api/v2/version 

### Response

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

# Verify whether MSSISDN already belongs to an user or not

### Endpoint /api/v2/auth/signup/existence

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