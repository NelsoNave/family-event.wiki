# RSVP API Documentation

## 1. Get Event and User Information

### Endpoint
GET /api/v1/rsvp/event/{event_id}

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
POST /api/v1/rsvp/event/{event_id}/submit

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

### Error Responses
| Status Code | Description                    |
|-------------|--------------------------------|
| 400         | Invalid request parameters     |
| 404         | Event not found               |
| 409         | RSVP already submitted        |
| 500         | Internal server error         |

## 3. Update User Information

### Endpoint
PATCH /api/v1/rsvp/user

### Description
Updates user information (when name is changed).

### Request Body
```json
{
  "name": "string",
  "email": "string"
}
```

### Response
```json
{
  "success": boolean,
  "message": "string"
}
```

## 4. Update Family Information

### Endpoint
PATCH /api/v1/rsvp/family

### Description
Updates family information (when companion information is changed).

### Request Body
```json
{
  "family": [
    {
      "id": "string",
      "name": "string"
    }
  ]
}
```

### Response
```json
{
  "success": boolean,
  "message": "string"
}
```

## Common Response Codes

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
- Datetime format follows ISO 8601 standard (YYYY-MM-DDTHH:mm:ssZ)
- Endpoints requiring authentication need Authorization header

