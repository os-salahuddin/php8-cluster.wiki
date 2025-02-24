# Welcome to the stpay-personal-docs wiki!

### Features:
- Auth
- Profile
- Saved Wallet
- History
- Add money
- Send Money
- Request money
- Make Payment
- Pay Bill
- Bank Beneficiary
- MFS Beneficiary
- Card Bill Payment
- Offer & Promotions


### Overview of the APIS

Total endpoints: 176

### API consumed by:
Mobile App: 71

Sudo API: xx


### Outbound dependencies:

- Our microservice does not make outbound requests, except to third-party banks.
- All bank integrations must go through personal API. Already integrated are: SEBL, BRAC, MTB, EBL, CBL, Bkash, Nagad and Upay.


### Others Misc API Endpoint Usage

## Deshi Invoice  
- **Endpoints:** (12)  
  - `GET /api/v1/invoice/bill-amount-receivable`  
  - `GET /api/v1/invoice/bill-amount-payable`  
- **Status:** Not used currently  

## Deals  
- **Status:** Not used currently  

## Forgot Password  
- **Status:** Not used (Replaced by PIN-based authentication)  

## Bank & Branch List  
- **Status:** Created for future implementation (Not in use currently)  

### Notification  
- **Status:** Used by the mobile app for notifications  

### Shop Promotions  
- **Status:** Used by the mobile app  

### Voucher  
- **Status:** Not used currently  
