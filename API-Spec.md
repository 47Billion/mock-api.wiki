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

## Module - A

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

### Profile Summry

```
GET /profileSummry 
X-Access-Token: jafskkfjkjsa2929248242ewndqwjor4u2040qwondljq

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
X-Access-Token: jafskkfjkjsa2929248242ewndqwjor4u2040qwondljq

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
PUT feeds/like 
X-Access-Token: jafskkfjkjsa2929248242ewndqwjor4u2040qwondljq
{
    "like":1            // 1 / -1
}

200
{
    "success": true
}
```

### Commnets

```
GET feeds/comments 
X-Access-Token: jafskkfjkjsa2929248242ewndqwjor4u2040qwondljq
{
    "feedId":5652      
}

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
POST feeds/comments 
X-Access-Token: jafskkfjkjsa2929248242ewndqwjor4u2040qwondljq
{
    "postId":65485,
    "comment": "Lorem ipsum dolor sit amet, consectetur adipiscing elit"
}

200
{
  "success": true
}
```

### Post Reply 

```
POST feeds/reply 
X-Access-Token: jafskkfjkjsa2929248242ewndqwjor4u2040qwondljq
{
    "commentId":65485,
    "reply": "Lorem ipsum dolor sit amet, consectetur adipiscing elit"
}

200
{
  "success": true
}
```

### Share Post 

```
POST feeds/share 
X-Access-Token: jafskkfjkjsa2929248242ewndqwjor4u2040qwondljq
{
    "postId":65485
}

200
{
  "success": true
}
```

### Hide Post 

```
POST feeds/hide 
X-Access-Token: jafskkfjkjsa2929248242ewndqwjor4u2040qwondljq
{
    "postId":65485
}

200
{
  "success": true
}
```

### Report this Post 

```
POST feeds/report 
X-Access-Token: jafskkfjkjsa2929248242ewndqwjor4u2040qwondljq
{
    "postId":65485
}

200
{
  "success": true
}
```

### Unfollow Post 

```
POST feeds/unfollow 
X-Access-Token: jafskkfjkjsa2929248242ewndqwjor4u2040qwondljq
{
    "postId":65485
}

200
{
  "success": true
}
```

### Job Openings

```
GET /jobOpenings 
X-Access-Token: jafskkfjkjsa2929248242ewndqwjor4u2040qwondljq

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
X-Access-Token: jafskkfjkjsa2929248242ewndqwjor4u2040qwondljq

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
X-Access-Token: jafskkfjkjsa2929248242ewndqwjor4u2040qwondljq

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
X-Access-Token: jafskkfjkjsa2929248242ewndqwjor4u2040qwondljq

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