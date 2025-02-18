# RSVP API Documentation

## 1. Get Event and User Information

### Endpoint
GET /api/v1/event/{event_id}/rsvp-form

### Description
Retrieves event details and logged-in user information (if available).

### Path Parameters
| Parameter | Type   | Required | Description |
|-----------|--------|----------|-------------|
| event_id  | string | Yes      | Event ID    |

### Response
```json
{
  "event": {
    "id": "string",
    "title": "string",
    "thumbnail": "string",
    "startTime": "datetime",
    "endTime": "datetime"
  },
  "user": {
    "name": "string",
    "email": "string",
    "family": [
      {
        "id": "string",
        "name": "string"
      }
    ]
  }
}
```

## 2. Submit RSVP Response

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
  "response": {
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
    "termsAccepted": boolean,
    "updateUserInfo": boolean,
    "updateFamilyInfo": boolean
  }
}
```

### Response
```json
{
  "success": boolean,
  "message": "string",
  "rsvpId": "string"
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

