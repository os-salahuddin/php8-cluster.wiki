# Flight Reissue
A flight reissue refers to the process of issuing a new airline ticket to replace an existing one, often due to changes in the travel itinerary.

Some Itenary Change Case : 
- Date or Time Changes
- Route Changes
- Name Corrections
- Class of Service Changes
- Or Change anything related to flight

## Eligibility

This route helps us to determine wheather the flight booked by the user , is eligible for reissue or not.

### Eligibility Initiate Request
 
 [GET] http://127.0.0.1:1338/api/v2/flight/reissue/eligibility?bookingCode=STFL17179228397397
 
 The table below provides details about the parameters that should be included in the Reissue eligibility:

| Parameter         | Type    | Description                                            | Always Present |
|-------------------|---------|--------------------------------------------------------|----------------|
| bookingCode        | string  | Booking Code    | Yes            |
| reissueCode        | string  | If it is a reissue of an reissue then reissue code is required    | No           |

### Reissue Eligibility Request Example (Not Reissue):
JSON
{
    "bookingCode": "STFL17179228397397"
}


### Reissue Eligibility Response Format : 
JSON
{
  "success": true,
  "message": "Success",
  "response": {
    "automationSupported": true,
    "isNoShowReissue": false,
    "isNoShowPeriodOver": false,
    "isPartiallyFlown": false,
    "isNoShowReissueable": false,
    "paxSelectionType": "MULTIPLE",
    "paxSelectionMsg": "You can select more than one traveller at once. Reissuing this ticket will affect all the selected travellers according to the airline's policy.",
    "selectFlightMsg": null,
    "isJourneyChange": true,
    "cabinClass": "Economy",
    "cabinClassUpgradeable": true,
    "pendingModifications": [],
    "skipSelection": false,
    "reissueSearchId": null,
    "bookingCode": "STFL17179228397397",
    "travellers": [
      {
        "id": "9976651873758",
        "name": "JACK FROST",
        "title": "MR",
        "surName": "FROST",
        "givenName": "JACK",
        "gender": "Male",
        "code": "0676bbb4247bfbd8268ac61c53fc0677",
        "hash": "0676bbb4247bfbd8268ac61c53fc0677",
        "eTicket": "9976651873758",
        "eticket": "9976651873758",
        "emdTicket": null,
        "travellerType": "Adult",
        "passportNumber": "12345678",
        "passportExpireDate": "2024-10-24T00:00:00.000Z",
        "dateOfBirth": "24/04/1984",
        "mobileNumber": "880111111111111",
        "email": "mahabubalam@sharetrip.net",
        "nationality": "BD",
        "nationalityDetails": {
          "code": "BD",
          "name": "Bangladesh"
        },
        "primaryContact": "Yes",
        "address1": "",
        "frequentFlyerNumber": "",
        "passportCopy": null,
        "visaCopy": null,
        "luggageCode": [],
        "travelInsurance": null,
        "baggageInsurance": null,
        "ticketStatus": "ISSUED",
        "paxAssociated": null,
        "paxNumber": "1.1",
        "seatCode": [],
        "hasPendingModification": false,
        "pendingModification": null
      }
    ],
    "flights": [
      {
        "uuid": "1up1lx7auuex18",
        "originCode": "DAC",
        "destinationCode": "CXB",
        "origin": {
          "airport": "Hazrat Shahjalal International Airport",
          "city": "Dhaka",
          "code": "DAC",
          "country": "BD"
        },
        "destination": {
          "airport": "Cox's Bazar Airport",
          "city": "Cox's Bazar",
          "code": "CXB",
          "country": "BD"
        },
        "departure": {
          "dateTime": "2024-08-01 15:30:00",
          "timezone": 6
        },
        "isFlyDatePassed": false,
        "flightStatusMsg": null,
        "flightStatusOptions": []
      }
    ]
  }
}

### Reissue Eligibility Response Format


| Property                               | Type     | Description                                                         | Always Present |
|----------------------------------------|----------|---------------------------------------------------------------------|----------------|
| success                              | boolean  | Indicates if the operation was successful.                           | Yes            |
| message                              | string   | A message related to the operation.                                 | Yes            |
| response.automationSupported         | boolean  | Indicates if automation is supported for this reissue.              | Yes            |
| response.isNoShowReissue             | boolean  | Indicates if the ticket is eligible for No Show reissue.            | Yes            |
| response.isNoShowPeriodOver          | boolean  | Indicates if No Show period is over for the ticket.                 | Yes            |
| response.isPartiallyFlown            | boolean  | Indicates if the ticket is partially flown.                         | Yes            |
| response.isNoShowReissueable         | boolean  | Indicates if the ticket is reissueable due to No Show.              | Yes            |
| response.paxSelectionType            | string   | Type of passenger selection (e.g., "MULTIPLE").                     | Yes            |
| response.paxSelectionMsg             | string   | Message related to passenger selection.                             | Yes            |
| response.selectFlightMsg             | string   | Message related to flight selection.                                | Yes            |
| response.isJourneyChange             | boolean  | Indicates if the journey has changed.                               | Yes            |
| response.cabinClass                  | string   | Cabin class of the ticket (e.g., "Economy").                        | Yes            |
| response.cabinClassUpgradeable       | boolean  | Indicates if the cabin class is upgradeable.                        | Yes            |
| response.pendingModifications        | array    | List of pending modifications.                                      | Yes            |
| response.skipSelection               | boolean  | Indicates if passenger selection should be skipped.                 | Yes            |
| response.reissueSearchId             | string   | Reissue search ID.                                                   | Yes            |
| response.bookingCode                 | string   | Booking code of the ticket.                                         | Yes            |
| response.travellers                  | array    | List of travellers, [Flight Travellers](https://github.com/sharetripnet/flight-gateway/wiki/VRR-Common-Interfaces#traveller).                                                  | Yes            |
| response.flights                     | array    | List of flights.                                                     | Yes            |
| response.flights.uuid                | string   | Unique ID of the flight.                                            | Yes            |
| response.flights.originCode          | string   | Origin code of the flight.                                          | Yes            |
| response.flights.destinationCode     | string   | Destination code of the flight.                                     | Yes            |
| response.flights.origin              | object   | Origin details of the flight.                                        | Yes            |
| response.flights.destination         | object   | Destination details of the flight.                                   | Yes            |
| response.flights.departure           | object   | Departure details of the flight.                                     | Yes            |
| response.flights.isFlyDatePassed     | boolean  | Indicates if the flight date has passed.                             | Yes            |
| response.flights.flightStatusMsg     | string   | Flight status message.                                              | Yes            |
| response.flights.flightStatusOptions | array    | List of flight status options.                                       | Yes            |



---
## Quotation 

### Quotation Request 

 [POST] http://127.0.0.1:1338/api/v2/flight/reissue/quotation

###  Quotation Request Example : 
JSON
{
  "success": true,
  "message": "Success",
  "response": {
    "success": true,
    "reissueSearchId": "4e2f3a70-264d-11ef-bcb2-e95bc541c293",
    "manualSearchId": null,
    "expiresAt": "2024-06-11 10:44:53",
    "automationSupported": true,
    "limit": 20,
    "totalRecords": 3,
    "page": 1,
    "sortBy": "CHEAPEST",
    "matchedFlights": [],
    "filters": {
      "minPrice": 0,
      "maxPrice": 1300,
      "airlines": [
        {
          "code": "BG",
          "short": "Biman Bangladesh Airlines",
          "full": "Biman Bangladesh Airlines",
          "logo": "https://tbbd-flight.s3.ap-southeast-1.amazonaws.com/airlines-logo/BG.png",
          "count": 3,
          "minPrice": 1300
        }
      ],
      "aircrafts": [
        {
          "code": "DH8",
          "model": "DEHAVILLAND DASH 8"
        }
      ],
      "layovers": [],
      "numberOfStops": [
        {
          "value": 0,
          "label": "Direct"
        }
      ],
      "baggagePolicies": [
        {
          "unit": "kg",
          "weight": 20,
          "details": "20 kg"
        }
      ],
      "isRefundable": [
        {
          "key": "Non Refundable",
          "value": 0
        },
        {
          "key": "Refundable",
          "value": 1
        }
      ],
      "schedule": {
        "schedules": [
          {
            "label": "00-06 AM",
            "from": "00:00",
            "to": "06:00"
          },
          {
            "label": "06-12 PM",
            "from": "06:00",
            "to": "12:00"
          },
          {
            "label": "12-06 PM",
            "from": "12:00",
            "to": "18:00"
          },
          {
            "label": "06-12 AM",
            "from": "18:00",
            "to": "24:00"
          }
        ],
        "arrivalCities": [
          {
            "airport": "Hazrat Shahjalal International Airport",
            "city": "Dhaka",
            "code": "DAC",
            "country": "Bangladesh"
          }
        ],
        "departureCities": [
          {
            "airport": "Cox's Bazar Airport",
            "city": "Cox's Bazar",
            "code": "CXB",
            "country": "Bangladesh"
          }
        ]
      },
      "sort": {
        "earliestFlightTime": "07:25 AM",
        "fastestDuration": 75,
        "cheapestPrice": 0
      }
    },
    "travellers": [
      {
        "id": "9976651873758",
        "name": "JACK FROST",
        "title": "MR",
        "surName": "FROST",
        "givenName": "JACK",
        "gender": "Male",
        "code": "0676bbb4247bfbd8268ac61c53fc0677",
        "hash": "0676bbb4247bfbd8268ac61c53fc0677",
        "eTicket": "9976651873758",
        "eticket": "9976651873758",
        "emdTicket": null,
        "travellerType": "Adult",
        "passportNumber": "12345678",
        "passportExpireDate": "2024-10-24T00:00:00.000Z",
        "dateOfBirth": "24/04/1984",
        "mobileNumber": "880111111111111",
        "email": "mahabubalam@sharetrip.net",
        "nationality": "BD",
        "nationalityDetails": {
          "code": "BD",
          "name": "Bangladesh"
        },
        "primaryContact": "Yes",
        "address1": "",
        "frequentFlyerNumber": "",
        "passportCopy": null,
        "visaCopy": null,
        "luggageCode": [],
        "travelInsurance": null,
        "baggageInsurance": null,
        "ticketStatus": "ISSUED",
        "paxAssociated": null,
        "paxNumber": "1.1",
        "seatCode": [],
        "hasPendingModification": false,
        "pendingModification": null
      }
    ],
    "oldItinerary": {
      "providerCode": "d70b39f8fb33ca583f68c944214976b3",
      "sequenceCode": "sbbgdc641b2c3d8e41e6935b2039fad7e555",
      "automationSupported": null,
      "isFromCache": false,
      "deal": null,
      "gatewayCurrency": "ALL",
      "instantPurchase": true,
      "isDomestic": true,
      "isRefundable": true,
      "points": {
        "earn": 0
      },
      "refundableMsg": "",
      "totalDuration": 75,
      "attachment": false,
      "attachmentMessage": null,
      "departStartDate": {
        "date": "2024-08-01",
        "time": "15:30:00",
        "timezone": 6
      },
      "currency": "BDT",
      "displayPrice": {
        "discount": 5,
        "perAdultBreakdown": {
          "currency": "BDT",
          "base": 6024,
          "tax": 975,
          "total": 6999
        },
        "perChildBreakdown": {
          "currency": "BDT",
          "base": 0,
          "tax": 0,
          "total": 0
        },
        "perInfantBreakdown": {
          "currency": "BDT",
          "base": 0,
          "tax": 0,
          "total": 0
        },
        "totalFare": {
          "currency": "BDT",
          "base": 6024,
          "tax": 975,
          "advanceIncomeTax": 0,
          "total": 6698,
          "promotionalAmount": 6698
        },
        "miniRules": null
      },
      "legs": [
        {
          "searchCode": "1up1lx7auuex18",
          "airlines": {
            "code": "BG",
            "short": "Biman Bangladesh Airlines",
            "full": "Biman Bangladesh Airlines Limited",
            "logo": "https://tbbd-flight.s3.ap-southeast-1.amazonaws.com/airlines-logo/BG.png"
          },
          "origin": {
            "airport": "Hazrat Shahjalal International Airport",
            "city": "Dhaka",
            "code": "DAC",
            "country": "BD"
          },
          "destination": {
            "airport": "Cox's Bazar Airport",
            "city": "Cox's Bazar",
            "code": "CXB",
            "country": "BD"
          },
          "marketingAirline": "BG",
          "operatedBy": "BG",
          "stop": 0,
          "isHiddenStopExist": false,
          "arrivalDateTime": {
            "date": "2024-08-01",
            "time": "16:45:00",
            "timezone": 6
          },
          "departureDateTime": {
            "date": "2024-08-01",
            "time": "15:30:00",
            "timezone": 6
          },
          "duration": 75,
          "segments": [
            {
              "searchCode": "1up1lx7auuex18",
              "sequenceNumber": 2,
              "flightNumber": "437",
              "marketingAirline": "BG",
              "operatedBy": "BG",
              "aircraft": {
                "code": "DH8",
                "model": "DEHAVILLAND DASH 8"
              },
              "airlines": {
                "code": "BG",
                "short": "Biman Bangladesh Airlines",
                "full": "Biman Bangladesh Airlines Limited",
                "logo": "https://tbbd-flight.s3.ap-southeast-1.amazonaws.com/airlines-logo/BG.png"
              },
              "origin": {
                "airport": "Hazrat Shahjalal International Airport",
                "city": "Dhaka",
                "code": "DAC",
                "country": "BD"
              },
              "destination": {
                "airport": "Cox's Bazar Airport",
                "city": "Cox's Bazar",
                "code": "CXB",
                "country": "BD"
              },
              "arrivalDateTime": {
                "date": "2024-08-01",
                "time": "16:45:00",
                "timezone": 6
              },
              "departureDateTime": {
                "date": "2024-08-01",
                "time": "15:30:00",
                "timezone": 6
              },
              "duration": 75,
              "hiddenStopAirport": null,
              "originTerminal": "D",
              "destinationTerminal": null,
              "baggage": {
                "unit": "KG",
                "weight": 20,
                "details": ""
              },
              "cabin": "Economy",
              "cabinCode": "Y",
              "hiddenStop": {},
              "resBookDesigCode": null,
              "transitTime": 0
            }
          ]
        }
      ]
    }
  }
}

### Reissue Quotation Response Format : 

| Property                               | Type     | Description                                                         | Always Present |
|----------------------------------------|----------|---------------------------------------------------------------------|----------------|
| success                              | boolean  | Indicates if the operation was successful.                           | Yes            |
| message                              | string   | A message related to the operation.                                 | Yes            |
| response.success                     | boolean  | Indicates if the reissue search was successful.                     | Yes            |
| response.reissueSearchId             | string   | Unique ID of the reissue search.                                    | Yes            |
| response.manualSearchId              | string   | Unique ID of the manual search.                                     | Yes            |
| response.expiresAt                    | string   | Expiration date and time of the reissue search.                     | Yes            |
| response.automationSupported         | boolean  | Indicates if automation is supported for this reissue.              | Yes            |
| response.limit                       | number   | Number of records per page.                                         | Yes            |
| response.totalRecords                | number   | Total number of records.  (total flights)                                          | Yes            |
| response.page                        | number   | Current page number.                                                | Yes            |
| response.sortBy                      | string   | Sorting criteria.                                                  | Yes            |
| response.matchedFlights              | array    | List of matched flights. [Flight Itinerary](https://github.com/sharetripnet/flight-gateway/wiki/VRR-Common-Interfaces#flight-itinerary).                                            | Yes            |

## Quotation Filter

### Quotation Filter Request 

 [POST] http://127.0.0.1:1338/api/v2/flight/reissue/quotation-filter

###  Quotation Request Example : 
JSON
{
    "reissueSearchId": "183f1e00-2655-11ef-bcb2-e95bc541c293",
    "sortBy": "EARLIEST",
    "page": 1,
    "limit": 20,
    "numberOfStops": [],
    "baggage": [],
    "isRefundable": false,
    "minPrice": 100,
    "maxPrice": 5000000,
    "maxDuration": 75,
    "maxLayoverDuration": 1000,
    "airlines": [],
    "departureSchedules": [],
    "arrivalSchedules": [],
    "layover": [],
    "aircraft": []
}

 The table below provides details about the parameters that should be included in the Reissue Quotation Filter:

| Parameter         | Type    | Description                                            | Always Present |
|-------------------|---------|--------------------------------------------------------|----------------|
| sortBy          | string  | Filter Options (e.g EARLIEST, CHEAPEST)                 | Yes  |
| page            | number  | Page no for pagination                                  | No  |
| limit           | number  | For Pagination                                          | No  |
| numberOfStops        | Array | Number of stops the flight is gonna take | No  |
| baggage        | Array | Baggage amount   | No  |
| isRefundable        | Boolean  | Indicates if it's refundable or not   | No  |
| minPrice        | number  | Minimum price for filter | No  |
| maxPrice        | number | Max price for filter  | No  |
| maxDuration        | number(in mins)  | Maximum Duration wanted for the flight   | No  |
| maxLayoverDuration        | number (in mins)  | Number of maximum mins that A layover in a flight is a stop at an intermediate airport between the origin and destination, where passengers wait for a connecting flight.   | No  |
| airlines        | Array  | The Airlines the passengers want to travel with  | No  |
| departureSchedules        | Array  | Departure Schedules  | No  |
| arrivalSchedules        | Array  | Arrival Schedules   | No  |
| layover        | Array  | Layover Duration   | No  |
| aircraft        | Array  | Aircraft of choice   | No  |

### Quotation Filter Response : 
JSON
{
    "success": true,
    "message": "Success",
    "data": {
        "response": {
            "success": true,
            "reissueSearchId": "183f1e00-2655-11ef-bcb2-e95bc541c293",
            "expiresAt": "2024-06-11 11:40:39",
            "automationSupported": true,
            "limit": 20,
            "totalRecords": 2,
            "matchedFlights": [
                {
                    "providerCode": "d70b39f8fb33ca583f68c944214976b3",
                    "sequenceCode": "1m31lx7h3gu1182",
                    "automationSupported": true,
                    "isFromCache": false,
                    "deal": null,
                    "gatewayCurrency": "ALL",
                    "instantPurchase": false,
                    "isDomestic": true,
                    "isRefundable": false,
                    "points": {
                        "earn": 0
                    },
                    "refundableMsg": "",
                    "totalDuration": 75,
                    "attachment": false,
                    "attachmentMessage": null,
                    "departStartDate": {
                        "date": "2024-08-10",
                        "time": "11:30:00",
                        "timezone": 6
                    },
                    "currency": "BDT",
                    "displayPrice": {
                        "discount": 0,
                        "perAdultBreakdown": {
                            "currency": "BDT",
                            "base": 0,
                            "tax": 0,
                            "total": 0
                        },
                        "perChildBreakdown": {
                            "currency": "BDT",
                            "base": 0,
                            "tax": 0,
                            "total": 0
                        },
                        "perInfantBreakdown": {
                            "currency": "BDT",
                            "base": 0,
                            "tax": 0,
                            "total": 0
                        },
                        "totalFare": {
                            "currency": "BDT",
                            "base": 0,
                            "tax": 0,
                            "fareDifference": 0,
                            "airlinesFee": 1000,
                            "stFee": 300,
                            "advanceIncomeTax": 0,
                            "total": 1300,
                            "promotionalAmount": 1300
                        },
                        "miniRules": null
                    },
                    "legs": [
                        {
                            "searchCode": "1m31lx7h3gu218",
                            "airlines": {
                                "code": "BG",
                                "short": "Biman Bangladesh Airlines",
                                "full": "Biman Bangladesh Airlines",
                                "logo": "https://tbbd-flight.s3.ap-southeast-1.amazonaws.com/airlines-logo/BG.png"
                            },
                            "origin": {
                                "airport": "Hazrat Shahjalal International Airport",
                                "city": "Dhaka",
                                "code": "DAC",
                                "country": "Bangladesh"
                            },
                            "destination": {
                                "airport": "Cox's Bazar Airport",
                                "city": "Cox's Bazar",
                                "code": "CXB",
                                "country": "Bangladesh"
                            },
                            "marketingAirline": "BG",
                            "operatedBy": "BG",
                            "stop": 0,
                            "isHiddenStopExist": false,
                            "arrivalDateTime": {
                                "date": "2024-08-10",
                                "time": "12:45:00",
                                "timezone": 6
                            },
                            "departureDateTime": {
                                "date": "2024-08-10",
                                "time": "11:30:00",
                                "timezone": 6
                            },
                            "duration": 75,
                            "segments": [
                                {
                                    "searchCode": "1m31lx7h3gu218",
                                    "sequenceNumber": 2,
                                    "flightNumber": "435",
                                    "marketingAirline": "BG",
                                    "operatedBy": "BG",
                                    "aircraft": {
                                        "code": "DH8",
                                        "model": "DEHAVILLAND DASH 8"
                                    },
                                    "airlines": {
                                        "code": "BG",
                                        "short": "Biman Bangladesh Airlines",
                                        "full": "Biman Bangladesh Airlines",
                                        "logo": "https://tbbd-flight.s3.ap-southeast-1.amazonaws.com/airlines-logo/BG.png"
                                    },
                                    "origin": {
                                        "airport": "Hazrat Shahjalal International Airport",
                                        "city": "Dhaka",
                                        "code": "DAC",
                                        "country": "Bangladesh"
                                    },
                                    "destination": {
                                        "airport": "Cox's Bazar Airport",
                                        "city": "Cox's Bazar",
                                        "code": "CXB",
                                        "country": "Bangladesh"
                                    },
                                    "arrivalDateTime": {
                                        "date": "2024-08-10",
                                        "time": "12:45:00",
                                        "timezone": 6
                                    },
                                    "departureDateTime": {
                                        "date": "2024-08-10",
                                        "time": "11:30:00",
                                        "timezone": 6
                                    },
                                    "duration": 75,
                                    "hiddenStopAirport": null,
                                    "originTerminal": "D",
                                    "destinationTerminal": null,
                                    "baggage": {
                                        "unit": "kg",
                                        "weight": 20,
                                        "details": ""
                                    },
                                    "cabin": "Economy",
                                    "cabinCode": "Y",
                                    "hiddenStop": null,
                                    "resBookDesigCode": null,
                                    "transitTime": 0
                                }
                            ]
                        }
                    ]
                },
                {
                    "providerCode": "d70b39f8fb33ca583f68c944214976b3",
                    "sequenceCode": "1m31lx7h3gu3183",
                    "automationSupported": true,
                    "isFromCache": false,
                    "deal": null,
                    "gatewayCurrency": "ALL",
                    "instantPurchase": false,
                    "isDomestic": true,
                    "isRefundable": false,
                    "points": {
                        "earn": 0
                    },
                    "refundableMsg": "",
                    "totalDuration": 75,
                    "attachment": false,
                    "attachmentMessage": null,
                    "departStartDate": {
                        "date": "2024-08-10",
                        "time": "15:30:00",
                        "timezone": 6
                    },
                    "currency": "BDT",
                    "displayPrice": {
                        "discount": 0,
                        "perAdultBreakdown": {
                            "currency": "BDT",
                            "base": 0,
                            "tax": 0,
                            "total": 0
                        },
                        "perChildBreakdown": {
                            "currency": "BDT",
                            "base": 0,
                            "tax": 0,
                            "total": 0
                        },
                        "perInfantBreakdown": {
                            "currency": "BDT",
                            "base": 0,
                            "tax": 0,
                            "total": 0
                        },
                        "totalFare": {
                            "currency": "BDT",
                            "base": 0,
                            "tax": 0,
                            "fareDifference": 0,
                            "airlinesFee": 1000,
                            "stFee": 300,
                            "advanceIncomeTax": 0,
                            "total": 1300,
                            "promotionalAmount": 1300
                        },
                        "miniRules": null
                    },
                    "legs": [
                        {
                            "searchCode": "1m31lx7h3gu418",
                            "airlines": {
                                "code": "BG",
                                "short": "Biman Bangladesh Airlines",
                                "full": "Biman Bangladesh Airlines",
                                "logo": "https://tbbd-flight.s3.ap-southeast-1.amazonaws.com/airlines-logo/BG.png"
                            },
                            "origin": {
                                "airport": "Hazrat Shahjalal International Airport",
                                "city": "Dhaka",
                                "code": "DAC",
                                "country": "Bangladesh"
                            },
                            "destination": {
                                "airport": "Cox's Bazar Airport",
                                "city": "Cox's Bazar",
                                "code": "CXB",
                                "country": "Bangladesh"
                            },
                            "marketingAirline": "BG",
                            "operatedBy": "BG",
                            "stop": 0,
                            "isHiddenStopExist": false,
                            "arrivalDateTime": {
                                "date": "2024-08-10",
                                "time": "16:45:00",
                                "timezone": 6
                            },
                            "departureDateTime": {
                                "date": "2024-08-10",
                                "time": "15:30:00",
                                "timezone": 6
                            },
                            "duration": 75,
                            "segments": [
                                {
                                    "searchCode": "1m31lx7h3gu418",
                                    "sequenceNumber": 3,
                                    "flightNumber": "437",
                                    "marketingAirline": "BG",
                                    "operatedBy": "BG",
                                    "aircraft": {
                                        "code": "DH8",
                                        "model": "DEHAVILLAND DASH 8"
                                    },
                                    "airlines": {
                                        "code": "BG",
                                        "short": "Biman Bangladesh Airlines",
                                        "full": "Biman Bangladesh Airlines",
                                        "logo": "https://tbbd-flight.s3.ap-southeast-1.amazonaws.com/airlines-logo/BG.png"
                                    },
                                    "origin": {
                                        "airport": "Hazrat Shahjalal International Airport",
                                        "city": "Dhaka",
                                        "code": "DAC",
                                        "country": "Bangladesh"
                                    },
                                    "destination": {
                                        "airport": "Cox's Bazar Airport",
                                        "city": "Cox's Bazar",
                                        "code": "CXB",
                                        "country": "Bangladesh"
                                    },
                                    "arrivalDateTime": {
                                        "date": "2024-08-10",
                                        "time": "16:45:00",
                                        "timezone": 6
                                    },
                                    "departureDateTime": {
                                        "date": "2024-08-10",
                                        "time": "15:30:00",
                                        "timezone": 6
                                    },
                                    "duration": 75,
                                    "hiddenStopAirport": null,
                                    "originTerminal": "D",
                                    "destinationTerminal": null,
                                    "baggage": {
                                        "unit": "kg",
                                        "weight": 20,
                                        "details": ""
                                    },
                                    "cabin": "Economy",
                                    "cabinCode": "Y",
                                    "hiddenStop": null,
                                    "resBookDesigCode": null,
                                    "transitTime": 0
                                }
                            ]
                        }
                    ]
                }
            ],
            "filters": {
                "minPrice": 0,
                "maxPrice": 1300,
                "airlines": [
                    {
                        "code": "BG",
                        "short": "Biman Bangladesh Airlines",
                        "full": "Biman Bangladesh Airlines",
                        "logo": "https://tbbd-flight.s3.ap-southeast-1.amazonaws.com/airlines-logo/BG.png",
                        "count": 3,
                        "minPrice": 1300
                    }
                ],
                "aircrafts": [
                    {
                        "code": "DH8",
                        "model": "DEHAVILLAND DASH 8"
                    }
                ],
                "layovers": [],
                "numberOfStops": [
                    {
                        "value": 0,
                        "label": "Direct"
                    }
                ],
                "baggagePolicies": [
                    {
                        "unit": "kg",
                        "weight": 20,
                        "details": "20 kg"
                    }
                ],
                "isRefundable": [
                    {
                        "key": "Non Refundable",
                        "value": 0
                    },
                    {
                        "key": "Refundable",
                        "value": 1
                    }
                ],
                "schedule": {
                    "schedules": [
                        {
                            "label": "00-06 AM",
                            "from": "00:00",
                            "to": "06:00"
                        },
                        {
                            "label": "06-12 PM",
                            "from": "06:00",
                            "to": "12:00"
                        },
                        {
                            "label": "12-06 PM",
                            "from": "12:00",
                            "to": "18:00"
                        },
                        {
                            "label": "06-12 AM",
                            "from": "18:00",
                            "to": "24:00"
                        }
                    ],
                    "arrivalCities": [
                        {
                            "airport": "Hazrat Shahjalal International Airport",
                            "city": "Dhaka",
                            "code": "DAC",
                            "country": "Bangladesh"
                        }
                    ],
                    "departureCities": [
                        {
                            "airport": "Cox's Bazar Airport",
                            "city": "Cox's Bazar",
                            "code": "CXB",
                            "country": "Bangladesh"
                        }
                    ]
                },
                "sort": {
                    "earliestFlightTime": "07:25 AM",
                    "fastestDuration": 75,
                    "cheapestPrice": 0
                }
            }
        }
    }
}


## Quotation Select
### Quotation Select Request 

 [POST] http://127.0.0.1:1338/api/v2/flight/reissue/quotation-select
 
 ### Quotatoin Select Request Example 
 JSON
{
    "bookingCode": "STFL17179228397397",
    "reissueCode": null,
    "reissueSearchId": "183f1e00-2655-11ef-bcb2-e95bc541c293",
    "manualSearchId": null,
    "sequenceCode": "1m31lx7h3gu1182",
    "agencyNote": "Reason to change"
}


The table below provides description about the parameters included in Quotation Select Request: 
| Parameter         | Type    | Description                                            | Always Present |
|-------------------|---------|--------------------------------------------------------|----------------|
| bookingCode     | string  | Booking code for the flight                             | Yes  |
| reissueCode     | string  | Reissue code for the flight                             | No  |
| reissueSearchId | string  | Reissue search ID for the flight                        | Yes  |
| manualSearchId  | string  | Manual search ID for the flight                         | No  |
| sequenceCode    | string  | Sequence code for the flight                            | Yes  |
| agencyNote      | string  | Agency note for the flight                              | Yes  |

### Quotation Select Response 
JSON
{
    "success": true,
    "message": "Success",
    "data": {
        "response": {
            "success": true,
            "message": "Your reissue request has been submitted successfully. Our Flight team will provide you with an update shortly."
        }
    }
}

Description of Response : 
| Parameter         | Type    | Description                                            | Always Present |
|-------------------|---------|--------------------------------------------------------|----------------|
| success         | boolean | Indicates whether the request was successful            | Yes  |
| message         | string  | General message about the request                       | Yes  |
| data            | object  | Contains the response data                              | Yes  |
| data.response   | object  | Contains the response details                           | Yes  |
| data.response.success | boolean | Indicates whether the reissue request was successful | Yes  |
| data.response.message | string  | Detailed message about the reissue request          | Yes  |
## Book and Hold
### Book and Hold Request

 [POST] http://127.0.0.1:1338/api/v2/flight/reissue/book

### Book and Hold Request Example
JSON
{
    "reissueSearchId": "558280d0-2877-11ef-8154-09901f640958",
    "reissueSequenceCode": "1m31lxbcrxtn181",
    "gateWay": "fd79c97asrbo3wos0wesdrfsdescg8kkc880844kosdfgds",
    "cardSeries": "masx6qksedfga0kgk4ow8wcwooo4cks88gogdgsg"
}
// gateway and cardSeries credentials are conjured up, please ask for credentials when actually sending the request

Description of the parameters: 
| Parameter           | Type    | Description                            | Always Present |
|---------------------|---------|----------------------------------------|----------------|
| reissueSearchId   | string  | Reissue search ID for the flight       | Yes            |
| reissueSequenceCode | string | Flight sequence code for the flight reissue search  | Yes            |
| gateWay           | string  | Payment Gateway Credentials               | Yes            |
| cardSeries        | string  | Card series Credentials            | Yes            |

### Book and Hold Response : 
JSON
{
    "code": "SUCCESS",
    "message": "Success.",
    "response": {
        "reissueCode": "STFLRE1718168022018",
        "paymentRequired": false,
        "automationSupported": false
    }
}


Description of the parameters in Book and Hold Response : 
| Parameter            | Type    | Description                               | Always Present |
|----------------------|---------|-------------------------------------------|----------------|
| code               | string  | Status code of the response               | Yes            |
| message            | string  | Message accompanying the status code      | Yes            |
| reissueCode        | string  | Reissue code for the flight               | Yes            |
| paymentRequired    | boolean | Indicates if payment is required          | Yes            |
| automationSupported| boolean | Indicates if automation is supported      | Yes            |