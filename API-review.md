# Review API Documentation

## 1. Get Reviews

### Endpoint

GET /api/v1/events/{event_id}/reviews

### Description

Retrieves event's reviews. (host and guests can access)

### Response

```json
{
  "data": {
    "reviews": [
      {
        "id": number,
        "reviewText":"string",
        "userId": number,
        "user":{
          "name": "string",
          "profileImageUrl": "string"
        }
      }
    ]
  },
  "hasPostedReview": boolean
}
```

## 2. Get Review images

### Endpoint

GET /api/v1/events/{event_id}/review-images

### Description

Retrieves event's review images. (host and guests can access)

### Response

```json
{
  "data": {
    "reviewImages": [
      "string",
      "string"
    ]
  }
}
```

## 3. Create a review

### Endpoint

POST /api/v1/events/{event_id}/reviews

### Description

Creates a review for an event. (only guests can post)

### Request

```json
{
  "reviewText":"string",
  "images": [
    file
  ],
}
```

### Response

```json
{
  "success": true,
  "message": "string",
  "data": {
    "review": {
      "id": "string",
      "reviewText": "string",
      "imageUrl1": "string",
      "imageUrl2": "string",
      "imageUrl3": "string",
      "imageUrl4": "string"
    }
  }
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
