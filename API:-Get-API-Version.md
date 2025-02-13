# API: Get API Version  

## Endpoint  
`GET {{base_url}}/api/v2/version`

## Description  
Retrieves the current version of the API.

## Request  
### Method  
`GET`

### URL  


### Headers  
| Key            | Value                 | Required | Description                  |
|---------------|---------------------|----------|--------------------------------|
| `Accept`      | `application/json`    | ✅        | Specifies response format      |
| `Authorization` | `Bearer <token>`     | ✅        | Required for authentication    |

### Example Request  
```bash
curl --request GET '{{base_url}}/api/v2/version' \
     --header 'Accept: application/json' \
     --header 'Authorization: Bearer <your_token>'



Response
Success Response
✅ Status Code: 200 OK

{
    "code": 200,
    "messages": "API version retrieved successfully",
    "data": {
        "version": "2.1.0",
        "release_date": "2024-02-12"
    }
}


Error Responses
Unauthorized Access
❌ Status Code: 403 Forbidden

{
    "code": 403,
    "messages": "Unauthorized Access",
    "data": []
}

