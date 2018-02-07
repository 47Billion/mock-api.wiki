# Commons 

## Response Headers 
```
X-API-Version
X-API-Delay
```

## Error Response

```
HTTP Error Code
{
  "error": true, 
  "errorCode": 10987, 
  "errorMessage": "Message to display on the UI"
}
```

# Modules

## Landing

```
GET /landing

200 
{
  "videoUrl": "http://bixex.xom/assets/howitworksvideo.mp4", 
  "feeds": [
    {
      "id": 12,
      "discription": "Lorem ipsum dolor sit amet", 
      "title": "Lorem ipsum"
    }
  ]
}
```

