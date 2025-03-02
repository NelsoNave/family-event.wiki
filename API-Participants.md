# Guest API Documentation

## 1. Get Event Participants

### Endpoint

GET /api/v1/events/{event_id}/participants

### Description

Retrieves all participants for selected event.

### Response

```json
{
  "data": {
    "acceptedParticipants": [
      {
        "id": "string",
        "name": "string",
        "profileImageUrl": "string",
        "isAccepted": boolean,
        "isAttended": boolean,
        "messageToHost": "string",
        "restrictionNote": "string"
        }
    ],
    "declinedParticipants": [
        {
        "id": "string",
        "name": "string",
        "profileImageUrl": "string",
        "isAccepted": boolean,
        "isAttended": boolean,
        "messageToHost": "string",
        "restrictionNote": "string"
        }
    ],
    "tempParticipants": [
        {
        "id": "string",
        "name": "string",
        "isAttended": boolean,
        "messageToHost": "string",
        "restrictionNote": "string"
        }
    ]
  }
}
```

## 2. Get Who is Coming

### Endpoint

GET /api/v1/events/{event_id}/who-is-coming

### Description

Retrieves accepted participants (including temporary) for selected event.

### Response

```json
{
  "data": {
    "whoIsComing": [
      {
        "id": "string",
        "name": "string",
        "profileImageUrl?": "string",
      }
    ]
  }
}
```

## 3. Update Participant Attendance

### Endpoint

PATCH /api/v1/events/{event_id}/participants/{participant_id}/attendance

### Description

Updates the attendance status of a specific participant. (only host can access)

### Path Parameters

| Parameter      | Type   | Required | Description    |
| -------------- | ------ | -------- | -------------- |
| event_id       | string | Yes      | Event ID       |
| participant_id | string | Yes      | Participant ID |

### Request Body

```json
{
  "isAttended": boolean
}
```

### Response

```json
{
  "success": boolean,
  "message": "string",
}
```

## 4. Delete Participant

### Endpoint

DELETE /api/v1/events/{event_id}/participants/{participant_id}

### Description

Removes a participant from the event. (only host can access)

### Path Parameters

| Parameter      | Type   | Required | Description    |
| -------------- | ------ | -------- | -------------- |
| event_id       | string | Yes      | Event ID       |
| participant_id | string | Yes      | Participant ID |

### Response

```json
{
  "success": boolean,
  "message": "string"
}
```

## 5. Add temporary participant

### Endpoint

POST /api/v1/events/{event_id}/participants/temporary

### Description

Adds a temporary participant to the event. (only host can access)

### Path Parameters

| Parameter | Type   | Required | Description |
| --------- | ------ | -------- | ----------- |
| event_id  | string | Yes      | Event ID    |

### Request Body

```json
{
  "name": "string"
}
```

### Response

```json
{
  "success": boolean,
  "message": "string"
}
```

## 6. Update Temporary Participant Attendance

### Endpoint

PATCH /api/v1/events/{event_id}/participants/temporary/{participant_id}/attendance

### Description

Updates a temporary participant attendance. (only host can access)

### Request Body

```json
{
  "isAttended": boolean
}
```

### Response

```json
{
  "success": boolean,
  "message": "string"
}
```

## 7. Delete Temporary Participant

### Endpoint

DELETE /api/v1/events/{event_id}/participants/temporary/{participant_id}

### Description

Deletes a temporary participant from the event. (only host can access)

### Response

```json
{
  "success": boolean,
  "message": "string"
}
```

## Status Codes
| Status Code | Description           |
| ----------- | --------------------- |
| 200         | Success               |
| 400         | Bad Request           |
| 401         | Unauthorized          |
| 403         | Forbidden             |
| 404         | Not Found             |
| 500         | Internal Server Error |

## Notes

- All API responses are returned in JSON format
