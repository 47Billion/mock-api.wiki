# Commons 

### Request Headers

```
X-Access-Token   // Access token, for all APIs except for Signup & Login 
```

### Response Headers 
```Javascript
X-API-Version   // Current API Version
X-API-Delay     // Total time taken to complete the request
```

### Error Response

```
4xx|5xx
{
  "error": true, 
  "errorCode": 10987,    // Will be used for i18n, later in future. 
  "errorMessage": "Message to display on the UI"  // Default message in English for this errorCode 
}
```

### Success Response
> Only valid for response with no data. 

```
200
{
  "success": true, 
}
```

# Modules

### Landing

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

### Signup 

```
POST /signup 
X-Access-Token: jafskkfjkjsa2929248242ewndqwjor4u2040qwondljq 
{
  "hello": "world"
}

200
{
  "jwt": {
    "access": "<sccess-token>",
    "refresh": "<refresh-token>"   
  },
  "user": {
    "firstName": "",
    "lastName": "",
    "username": "",
    "profileImage": "" 
  }
}
```

