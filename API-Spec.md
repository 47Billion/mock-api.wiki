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

## Landing Page / Signup / Login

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
  "user": {
    "firstName": "",
    "lastName": "",
    "username": "",
    "profileImage": "",
    "userId":123
  }
}
```

### Reset Password 

```
POST /resetPassword 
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
POST /createNewPassword 
{
    "token":"sdfasdfasdsdfj3o4729342k3hv2sfhweur32y293ykh",
    "password":"Test!23"
}

200
{
  "success": true
}
```

## Activity

### Profile Summry

```
GET /profileSummry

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
PUT feeds/<feedId>/like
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
PUT feeds/<feedId>/unLike
{
    "like":false
}

200
{
    "success": true
}
```

### Commnets

```
GET feeds/<feedId>/comments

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
POST feeds/<feedId>/comments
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
POST feeds/<commentId>/reply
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
POST feeds/<feedId>/share

200
{
  "success": true
}
```

### Hide Post 

```
POST feeds/<feedId>/hide

200
{
  "success": true
}
```

### Report this Post 

```
POST feeds/<feedId>/report

200
{
  "success": true
}
```

### Unfollow Post 

```
POST feeds/<feedId>/unfollow

200
{
  "success": true
}
```

### Job Openings

```
GET /jobOpenings 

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
GET /peopleYouMayKnow

200
{
   "people":[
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
GET /bixesStartSpotlight 

200
{
   "user":[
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