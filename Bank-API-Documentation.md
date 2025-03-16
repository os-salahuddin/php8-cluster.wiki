# Official Docs

## Pdf Link

```
https://drive.google.com/drive/folders/1RF6QQhmV3IKU14vG2brTw5aK2Q-z8kbj
```


# MTB

## Add money initiate request

### URL

```
[POST] http://127.0.0.1:8001/api/v1/mtb/lb-execute/LinkAccountBankURL
```

### Sample request

```JSON
{
  "version": null,
  "timestamp": "20250311120353",
  "redirectURL": null,
  "originatorConversationId": "100xxxxxxxxxxxxxx023c1",
  "linkSessionId": "LSTP1xxxxxxxxxxxxxcfd6bd023c1",
  "kycInfo": {
    "dob": "23/10/1990",
    "nid": "19xxxxxxxxxx0",
    "nid2": "9xxxxxxxx2"
  },
  "userMSISDN": "01xxxxxxxx2",
  "accountNumber": "13xxxxxxxx3",
  "signature": "96700f67xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxfaba6"
}
```

### Sample Request Format

| Parameter                  | Type    | Description                   | Always Present |
|----------------------------|---------|-------------------------------|----------------|
| `version`                  | String  | API version                   | No             |
| `timestamp`                | String  | Request timestamp (YYYYMMDDHHMMSS) | Yes       |
| `redirectURL`              | String  | Redirect URL                   | No             |
| `originatorConversationId` | String  | Unique conversation ID         | Yes            |
| `linkSessionId`            | String  | Session ID for linking         | Yes            |
| `kycInfo.dob`              | String  | Date of birth (DD/MM/YYYY)     | Yes            |
| `kycInfo.nid`              | String  | National ID number             | Yes            |
| `kycInfo.nid2`             | String  | Additional NID                 | No             |
| `userMSISDN`               | String  | User's mobile number           | Yes            |
| `accountNumber`            | String  | Bank account number            | Yes            |
| `signature`                | String  | Security signature             | Yes            |


### Sample Response

```JSON
{
  "code": 422,
  "messages": [
    "Sorry! Could not initiate transaction : "
  ],
  "data": [[""]]
}
```


### Sample Response Format

| Parameter               | Type   | Description                                                         | Always Present |
|-------------------------|--------|---------------------------------------------------------------------|----------------|
| `code`                  | Int    | HTTP code (e.g., 200)                                               | Yes            |
| `messages`              | Array  | Result messages                                                     | Yes            |