#Per Transaction Limits

## Get User Balance
This API provides Per transaction Limits information

### URL

```
[GET] http://127.0.0.1:8282/api/v1/private/user/per-transaction-limits
```

### Sample Response


```JSON
{
    "code": 200,
    "messages": [
        "Limit found"
    ],
    "data": {
        "send_money_min": 10,
        "send_money_max": 50000,
        "add_money_min": 1,
        "add_money_max": 100000,
        "request_money_min": 1,
        "request_money_max": 100000,
        "bank_transfer_min": 1,
        "bank_transfer_max": 5000,
        "bank_transfer": 100000,
        "cc_bill_pay_min": 100,
        "cc_bill_pay_max": 90000,
        "send_money_criteria": [
            "Verified user can send max. ৳50,000 on each transaction.",
            "Daily limit on send money is ৳100,000.",
            "Monthly limit on send money is ৳400,000."
        ]
    }
}
```

### Sample Response Format

### Sample Response Format

| Parameter | Type | Description | Always Present |
| --- | --- | --- | --- |
| code | Int | HTTP code (e.g., 200) | Yes |
| messages | Array | Result messages | Yes |
| data.send_money_min | Int | Minimum amount allowed for sending money | Yes |
| data.send_money_max | Int | Maximum amount allowed for sending money | Yes |
| data.add_money_min | Int | Minimum amount allowed for adding money | Yes |
| data.add_money_max | Int | Maximum amount allowed for adding money | Yes |
| data.request_money_min | Int | Minimum amount allowed for requesting money | Yes |
| data.request_money_max | Int | Maximum amount allowed for requesting money | Yes |
| data.bank_transfer_min | Int | Minimum amount allowed for bank transfers | Yes |
| data.bank_transfer_max | Int | Maximum amount allowed for bank transfers | Yes |
| data.bank_transfer | Int | Maximum limit for total bank transfers | Yes |
| data.cc_bill_pay_min | Int | Minimum amount allowed for credit card bill payments | Yes |
| data.cc_bill_pay_max | Int | Maximum amount allowed for credit card bill payments | Yes |
| data.send_money_criteria | Array | List of rules regarding send money limits | Yes |
| data.send_money_criteria[] | String | Specific send money rule (e.g., max transaction limit, daily/monthly limit) | Yes |

