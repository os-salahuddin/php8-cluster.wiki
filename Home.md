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
- **Endpoints:** (22)  
  - `GET /api/v1/invoice/bill-amount-receivable`  
  - `GET /api/v1/invoice/bill-amount-payable`  
  - `GET /api/v1/invoice/total-sales`  
  - `GET /api/v1/invoice/my-items`  
  - `GET /api/v1/invoice/receivable-invoice`  
  - `GET /api/v1/invoice/receivable-invoice/1`  
  - `GET /api/v1/invoice/privacy-settings`  
  - `POST /api/v1/invoice/privacy-settings`  
  - `GET /api/v1/private/deshi-invoice-token`  
  - `GET /api/v1/invoice/invoice-statuses`  
  - `GET /api/v1/invoice/shop`  
  - `GET /api/v1/invoice/shop/search?search=bata`  
  - `GET /api/v1/invoice/shop/item/10000407`  
  - `GET /api/v1/invoice/shop/item/search/10000407`  
  - `GET /api/v1/invoice/shop/item/10000407/12`  
  - `GET /api/v1/invoice/orders/summary`  
  - `POST /api/v1/invoice/orders/execution`  
  - `GET /api/v1/invoice/orders`  
  - `GET /api/v1/invoice/orders/53`  
  - `GET /api/v1/invoice/orders/cancel/53`  
  - `GET /api/v1/invoice/business/categories`  
  - `GET /api/v1/invoice/shop/categories/10000407`  

- **Status:** Not used currently  

## Deals  
- **Endpoints:** (1)  
  - `GET /api/v1/private/deals`  
- **Status:** Not used currently  

## Forgot Password  
- **Endpoints:** (3)  
  - `POST /api/v1/auth/forgot-password/send-otp`
  - `POST /api/v1/auth/forgot-password/verify-otp`
  - `POST /api/v1/auth/forgot-password/reset`
- **Status:** Not used currently (Replaced by PIN-based authentication)  

## Bank & Branch List  
- **Endpoints:** (2)  
  - `GET /api/v1/private/banks`  
  - `GET /api/v1/bank/branches?bank_id=1`  
- **Status:** Created to use in future

### Notification  
- **Endpoints:** (3)  
  - `GET /api/v1/private/user/notifications`  
  - `POST /api/v1/private/user/notification`  
  - `POST /api/v1/private/user/notification/read-all`  
- **Status:** Used by the mobile app for notifications

### Shop Promotions  
- **Endpoints:** (1)  
  - `GET /api/v1/private/shop-promotions/show-all`  
- **Status:** Used by the mobile app  

### Voucher 
- **Endpoints:** (19)  
  - `GET /api/v1/private/wallet/voucher/categories`  
  - `GET /api/v1/private/wallet/voucher/brand/all?category_id=17`
  - `GET /api/v1/private/wallet/voucher/brands-of-home`
  - `GET /api/v1/private/wallet/voucher/brand/6f1926ce-01ec-4fdb-bba9-325bfd3b2578/offers`
  - `POST /api/v1/private/voucher/offer-purchase/summary`
  - `POST /api/v1/private/voucher/offer-purchase/execute`
  - `GET /api/v1/private/wallet/voucher/purchased`
  - `GET /api/v1/private/wallet/voucher/search?search=Aarong`
  - `GET /api/v1/categories`
  - `GET /api/v1/categories/12`
  - `GET /api/v1/brands/6f1926ce-01ec-4fdb-bba9-325bfd3b2578`
  - `GET /api/v1/purchase/history/d306ebdc-9f4f-4458-9cfd-349185a3e874`
  - `GET /api/v1/search/category/brand/Aarong`
  - `GET /api/v1/private/wallet/mobile-recharge/mobile-operators`
  - `GET /api/v1/private/wallet/mobile-recharge/summary-using-amount`
  - `GET /api/v1/private/wallet/mobile-recharge/execute`
  - `GET /api/v1/mobile-recharge/operators`
  - `POST /api/v1/purchase/execute`
  - `GET /api/v1/purchase/check/7843bd2a-0da3-408d-959b-f37b60c47ca6`

- **Status:** Not used currently  
