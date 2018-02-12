# Common Guidelines 

### Request Headers

> Every request (except Signup & Login) must carry these headers. 

```
X-Access-Token
```

### Response Headers 
> Every response must carry these headers. 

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
> Valid _only_ for responses with no data

```
200
{
  "success": true, 
}
```

# Modules

## 1. Landing Page / Signup / Login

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

> **TODO**: More details to be added for Social Media signups. 

```
POST /signup 
{
    "email":"demo@demo.com",
    "firstName":"userfirst", 
    "lastName":"userlast", 
    "password": "Demo!234",
    "socialLogin":{                       // Will be used in case of social login. 
        "provider":"google",
        "providerLoginId":"133650",
        "profilePicUrl": "http://google.com/username/username.jpg"
    }
}

200
{
  "success": true
}
```

### Login 

```
POST /login 
{
    "username":"demo@demo.com",
    "password": "Demo!234"
}

200
{
  "jwt": {
    "access": "<sccess-token>",
    "refresh": "<refresh-token>"   
  },
  "firstLogin":true,
  "user": {
    "firstName": "",
    "lastName": "",
    "username": "",
    "profileImage": "",
    "userId": 123
  }
}
```

### Forgot Password 

```
POST /password/forgot
{
    "email":"demo@demo.com"
}

200
{
  "success": true
}
```

### Reset Password 

```
POST /password/reset
{
    "token":"sdfasdfasdsdfj3o4729342k3hv2sfhweur32y293ykh",
    "password":"Test!23"
}

200
{
  "success": true
}
```

## 2. Activity

### Profile Summry

```
GET /profile

200
{
   "profileViews":30,
   "groups":32,
   "fanClubs":50,
   "refferal":4,
   "connections":120,
   "businessCards":23
   "profileStrength":50
}
```

### Feeds

```
GET /feeds

200
{
    "feeds":[
        {
            "profileDetail":{
                "id":1 ,
                "firstName":"John",
                "lastName":"Neo",
                "profileImage":"imgurl",
                "designation":"Business developer",
                "workplace":"AES corporation"
            },
            "text":"Lorem ipsum dolor sit amet, consectetur adipiscing elit", 
            "imageURL":["<imgUrl>","<imgUrl>","<imgUrl>"],
            "videoUrl":"<videoUrl>",
            "like":25,
            "dateTime":"1523554025",
            "comments":65
        },
        {
            "profileDetail":{
                "id":1 ,
                "firstName":"John",
                "lastName":"Neo",
                "profileImage":"imgurl",
                "designation":"Business developer",
                "workplace":"AES corporation"
            },
            "text":"Lorem ipsum dolor sit amet, consectetur adipiscing elit", 
            "imageURL":["<imgUrl>","<imgUrl>","<imgUrl>"],
            "videoUrl":"<videoUrl>",
            "like":25,
            "dateTime":"1523554025",
            "comments":65
        }
    ]
}
```

### Like

```
PUT /feeds/<feedId>/like
{
    "like":true
}

200
{
    "success": true
}
```

### UnLike

```
PUT /feeds/<feedId>/unLike
{
    "like":false
}

200
{
    "success": true
}
```

### Commnets

> **TODO**: Will add pagination for comment listing. 

```
GET /feeds/<feedId>/comments
200
{
    "commnets":[
        {
            "commentId":123,
            "text":"i like your post",
            "like":15,
            "reply":[
                {
                    "replyId":124,
                    "text":"i like your reply",
                    "like":18
                },
                {
                    "replyId":165,
                    "text":"i like your reply",
                    "like":18
                }
            ]
        },
        {
            "commentId":168,
            "text":"i like your post",
            "like":15,
            "reply":[
                {
                    "replyId":124,
                    "text":"i like your reply",
                    "like":18
                },
                {
                    "replyId":165,
                    "text":"i like your reply",
                    "like":18
                }
            ]
        }
    ]
}
```

### Post Comment 

```
POST /feeds/<feedId>/comments
{
    "comment": "Lorem ipsum dolor sit amet, consectetur adipiscing elit"
}

200
{
  "success": true
}
```

### Post Reply 

```
POST /feeds/<feedId>/comments/<commentId>/reply
{
    "reply": "Lorem ipsum dolor sit amet, consectetur adipiscing elit"
}

200
{
  "success": true
}
```

### Share Post 

```
POST /feeds/<feedId>/share

200
{
  "success": true
}
```

### Hide Post 

```
POST /feeds/<feedId>/hide

200
{
  "success": true
}
```

### Report this Post 

```
POST /feeds/<feedId>/report

200
{
  "success": true
}
```

### Unfollow Post 

```
POST /feeds/<feedId>/unfollow

200
{
  "success": true
}
```

## 3. Activity Sidebar

### Jobs Opening

```
GET /jobs 

200
{
   "jobs":[
    {
        "id":456,
        "title":"<Job Title>",
        "description":"Lorem ipsum dolor sit amet, consectetur adipiscing elit"
    },
    {
        "id":456,
        "title":"<Job Title>",
        "description":"Lorem ipsum dolor sit amet, consectetur adipiscing elit"
    }
   ]
}
```

### Enhance feed

```
GET /enhanceFeed

200
{
   "enhanceFeed":[
    {
        "id":456,
        "title":"<Job Title>",
        "description":"Lorem ipsum dolor sit amet, consectetur adipiscing elit",
        "image":"<Image URL>"
    },
    {
        "id":456,
        "title":"<Job Title>",
        "description":"Lorem ipsum dolor sit amet, consectetur adipiscing elit",
        "image":"<Image URL>"
    }
   ]
}
```

### People you may know

```
GET /people/recommendation

200
{
   "users":[
    {
        "userid":456,
        "firstName":"John",
        "lastName":"Neo"
        "post":"Career Consultant",
        "image":"<Image URL>",
        "description":"Lorem ipsum dolor sit amet, consectetur adipiscing elit"
    },
    {
        "userid":456,
        "firstName":"John",
        "lastName":"Neo"
        "post":"PHP Developer",
        "image":"<Image URL>",
        "description":"Lorem ipsum dolor sit amet, consectetur adipiscing elit"
    }
   ]
}
```

### Bixex Start and Spotlight

```
GET /spotlight 

200
{
   "users":[
    {
        "userid":456,
        "firstName":"John",
        "lastName":"Neo"
        "post":"Career Consultant",
        "image":"<Image URL>",
        "description":"Lorem ipsum dolor sit amet, consectetur adipiscing elit",
        "address":{
            "city":"Jacksonville",
            "state":"Florida"
        }
    },
    {
        "userid":456,
        "firstName":"John",
        "lastName":"Neo"
        "post":"PHP Developer",
        "image":"<Image URL>",
        "description":"Lorem ipsum dolor sit amet, consectetur adipiscing elit",
        "address":{
            "city":"Jacksonville",
            "state":"Florida"
        }
    }
   ]
}
```