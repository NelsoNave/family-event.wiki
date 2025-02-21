# RSVP API Documentation
## 1. Get Event Information

### Endpoint
GET /api/v1/events/{event_id}

### Description
Retrieves event details.

### Path Parameters
| Parameter | Type   | Required | Description |
|-----------|--------|----------|-------------|
| event_id  | string | Yes      | Event ID    |

### Response
```json
{
  "event": {
    "id": "string",
    "hostId": "string",
    "title": "string",
    "thumbnailUrl": "string",
    "startTime": "datetime",
    "endTime": "datetime",
    "country": "string",
    "postalCode": "string",
    "province": "string",
    "city": "string",
    "address1": "string",
    "address2": "string",
    "isAskRestriction": boolean,
    "theme": "string",
    "noteForNecessities": "string",
    "noteForThingsToBuy": "string",
  }
}
```

## 2. Get User Information

### Endpoint
GET /api/v1/me

### Description
Retrieves logged-in user information and family members

### Response
```json
{
  "user": {
    "id": "string",
    "name": "string",
    "profileImageUrl": "string",
    "email": "string",
    "userFamilies": [
      {
        "id": "string",
        "profileImageUrl": "string",
        "name": "string"
      }
    ]
  }
}
```

## 3. Submit RSVP Response

### Endpoint
POST /api/v1/event/{event_id}/rsvp-form

### Description
Submits an RSVP response and sends email notifications to both host and guest.

### Path Parameters
| Parameter | Type   | Required | Description |
|-----------|--------|----------|-------------|
| event_id  | string | Yes      | Event ID    |

### Request Body
```json
{
  "status": "ACCEPT" | "DECLINE",
  "restriction": "string",
  "guest": {
    "name": "string",
    "email": "string"
  },
  "companions": [
    {
      "name": "string"
    }
  ],
  "message": "string",
  "termsAccepted": boolean
}
```

### Response
```json
{
  "success": boolean,
  "message": "string"
}
```

### Status Codes
| Status Code | Description                    |
|-------------|--------------------------------|
| 200         | Success                        |
| 400         | Bad Request                    |
| 401         | Unauthorized                   |
| 403         | Forbidden                      |
| 404         | Not Found                      |
| 500         | Internal Server Error          |

## Notes
- All API responses are returned in JSON format

