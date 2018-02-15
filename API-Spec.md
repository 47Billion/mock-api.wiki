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

## 4. Profile Builder

### Create Job Seeker Profile

```
POST /profileBuilder/jobSeeker/create
{
	"status": "Fresher",
	"total_years_of_experience": 0,
	"internship_or_project_list": [{
		"internship_or_project_name": "Hospital Managment "
	}],
	"exp_list": [{}],
	"education_list": [{
		"type": "degree",
		"field_of_study": "Computer sience ",
		"school_College_University": "RTU",
		"certificate_Name": "",
		"from": "01-07-2008",
		"to": "31-07-2012",
		"certification_Authority": "",
		"certification_URL": ""
	}, {
		"type": "certificatation",
		"field_of_study": "",
		"school_College_University": "",
		"certificate_Name": "Kyrion",
		"license_Number": "LICE-01244D",
		"from": "01-07-2008",
		"to": "31-07-2012",
		"certification_Authority": "IIT kanpur",
		"certification_URL": ""
	}],

	"emails": ["a@a.com", "b@b.com"],
	"phone_numbers": ["+91 12457893145", "01478 230120"],
	"websites": ["https://abc.com", "http://blogs.com"],
	"ddress_line_1": "764 steet no 8",
	"address_line_2": "In front of PVR cinema",
	"country": "India",
	"zipCode": "452001",
	"state": "MP",
	"city": "indore",

	"skills": ["Java", "Spring", "Hibernate", "Struts", "Javascript", "Html", "Css", "iReport", "React", "GO", "Node", "Mysql", "Oracle"],

	"interests": ["Job Opportunity", "Networking"]
}

200
{
  "success": true
}
```

### Create Business Profile

```
POST /profileBuilder/business/create
{
	"status": "Business Owner",
	"designation": "CTO",
	"company_name": "47 billion technology pvt ltd",
	"industry_exp_list": [{
		"industry_type": "Real State",
		"company_website": "https://99acre.com"
	}, {
		"industry_type": "Marketing",
		"company_website": "https://99acre.com"
	}],
	"education_list": [{
		"type": "degree",
		"field_of_study": "Computer sience",
		"school_College_University": "RTU",
		"certificate_Name": "",
		"from": "01-07-2008 ",
		"to": "31-07-2012",
		"certification_Authority": "",
		"Certification_URL": ""
	}, {
		"type": "",
		"certificatation": "",
		"field_of_study": "",
		"school_College_University": "",
		"certificate_Name": "Kyrion ",
		"license_Number": "LICE - 01244 D ",
		"from": "01-07-2008",
		"to": "31-07-2012",
		"certification_Authority": "IIT kanpur ",
		"certification_URL": ""
	}],

	"emails": ["a@a.com", "b@b.com"],
	"phone_numbers": ["+91 12457893145", "01478 230120"],
	"websites": ["https://abc.com", "http://blogs.com"],
	"address_line_1": "764 steet no 8",
	"address_line_2": "In front of PVR cinema",
	"country": "India",
	"zipCode": "452001",
	"state": "MP",
	"city": "indore",
	"year_of_establishment": "2018",
	"annual_revenue_sales": "> 10 lakhs",
	"no_of_employees": 50,
	"about_company": "",
	"services": "",
	"interests": ["Job Opportunity", "Networking"]
}

200
{
  "success": true
}

```

### Create Other Profile
```
POST /profileBuilder/other/create
{
	"status": "Freelancer",
	"website": "https://feework.com",
	"work_details_list": ["Real State", "Marketing"],
	"education_list": [{
		"type": "degree",
		"field_of_study": "Computer sience",
		"school_College_University": "RTU",
		"certificate_Name": "",
		"from": "01-07-2008",
		"to": "31-07-2012",
		"certification_Authority": "",
		"certification_URL": ""
	}, {
		"type": "certificatation",
		"field_of_study": "",
		"school_College_University": "",
		"certificate_Name": "Kyrion ",
		"License_Number": "LICE - 01244 D ",
		"from": "01 - 07 - 2008 ",
		"To": "31-07-2012",
		"certification_Authority": "IIT kanpur ",
		"certification_URL": ""
	}],

	"emails": ["a@a.com", "b@b.com"],
	"phone_numbers": ["+91 12457893145", "01478 230120"],
	"websites": ["https://abc.com", "http://blogs.com"],
	"address_line_1": "764 steet no 8",
	"address_line_2": "In front of PVR cinema",
	"country": "India",
	"zipCode": "452001",
	"state": "MP",
	"city": "indore",
	"about": "",
	"interests": ["Job Opportunity", "Networking"]
}

200
{
  "success": true
}

```

## 5. Connection

### Fetch Connection List
```
GET /connection/list/<page_no>/<offset> 

200
 {
	"totalCount": 2,
	"list": [{
			"connectionId": 1,
			"firstName": "Liam",
			"lastName": "Olivia ",
			"img": "images/lorem_ipsum_by_neosh.jpg",
			"post": "Founder",
			"companyName": "Tech-Nique Partners",
			"country": "USA",
			"city": "California"
		},
		{
			"connectionId": 2,
			"firstName": "Siam",
			"lastName": "Olivia ",
			"img": "images/lorem_ipsum_by_neosh.jpg",
			"post": "Founder",
			"companyName": "Tech-Nique Partners",
			"country": "USA",
			"city": "California"
		}
	]
}
```
### Refer Connection

```
POST /connection/refer/<connection_id>

200
{
  "success": true
}
```

### Remove Connection

```
POST /connection/remove/<connection_id>

200
{
  "success": true
}
```

### Block Connection

```
POST /connection/block/<connection_id>

200
{
  "success": true
}

```
### Filter Connection

```
POST /connection/filter
{
    "search_company":<search_term_company>,
    "search_keyword":<search_term_keyword>,
    "search_location":<search_term_location>,
    
}

200
{
	"totalCount": 2,
	"list": [{
			"connectionId": 1,
			"firstName": "Liam",
			"lastName": "Olivia ",
			"img": "images/lorem_ipsum_by_neosh.jpg",
			"post": "Founder",
			"companyName": "Tech-Nique Partners",
			"country": "USA",
			"city": "California"
		},
		{
			"connectionId": 2,
			"firstName": "Siam",
			"lastName": "Olivia ",
			"img": "images/lorem_ipsum_by_neosh.jpg",
			"post": "Founder",
			"companyName": "Tech-Nique Partners",
			"country": "USA",
			"city": "California"
		}
	]
}

```

## 6. GROUP

### Fetch Network Group List

```
GET /group/groups/<page_no>/<offset>

200
 {
	"totalCount": 1,
	"groups": [{
		"groupId": 1,
		"groupName": "Java",
		"newPostCount": 10,
		"img": "images/lorem_ipsum_by_neosh.jpg",
		"isPrivate": true,
		"groupType": "Networking Groups",
		"isAdmin": true,
		"memberCount": 120,
		"createDate": "01-07-2017 10:10:20"
	}]
}
```

### Fetch Referral Group List
```
GET /group/referrals/<page_no>/<offset>

200
 {
	"totalCount": 1,
	"referrals": [{
		"groupId": 1,
		"groupName": "Java",
		"newPostCount": 10,
		"img": "images/lorem_ipsum_by_neosh.jpg",
		"isPrivate": true,
		"groupType": "Referral Groups",
		"isAdmin": true,
		"memberCount": 120,
		"createDate": "01-07-2017 10:10:20"
	}]
}
```
### Create Group
```
POST /group/create
{
	"isPrivate": false,
	"groupType": "<group_type>", //group_type:0 => Networking Group ,1=> Business Group, 2=> Referral Group 
	"groupName": "PHP",
	"industry": "<industry_id>",
	"about": "",
	"file": {}
}

200
{
  "success": true
}

```

### Fetch Group Details

```
POST /group/details/<group_id>

200
{
	"groupId": 1,
	"groupName": "PHP",
	"newPostCount": 10,
	"img": "images/lorem_ipsum_by_neosh.jpg",
	"isPrivate": false,
	"groupType": {"group_type":1,"group_tye_desc":"Networking Group"},
	"isAdmin": true,
	"memberCount": 120,
	"createDate": "2016-05-19T12:00:00.000Z"
}
```
### Fetch Group Join Request List

```
GET /group/<group_id>/joinRequest/list

200
{
	"list": [{
			"requestId": 1,
			"requestorId": 12354,
			"name": "Tom Colbie",
			"img": "images/lorem_ipsum_by_neosh.jpg",
			"post": "Technical Consultant"
		},
		{
			"requestId": 2,
			"requestorId": 12354,
			"name": "Jacob Colbie",
			"img": "images/lorem_ipsum_by_neosh.jpg",
			"post": "Technical Head"
		}
	]
}
```

### Leave Group
```
POST /group/<group_id>/leave

200
{
  "success": true
}
```

### Group Join Request Status Change
```
POST /group/<group_id>/joinRequest/update/<request_id>/<is_accepted>

200
{
  "success": true
}

```
### Change Notification Setting

```
POST /group/<group_id>/settings/update/<notification_id> 
// notification_id:0=> All post,notification_id:1=> Connection's post, notification_id:2=>Off

200
{
  "success": true
}

```

### Group Inviation Sent
```
POST /group/<group_id>/invitePeople/requestSent/<[invite_people_ids]>

200
{
  "success": true
}

```

### Fetch Group Member List
```
GET /group/<group_id>/member/list/<page_no>/<offset>

200
{
	"totalCount": 2,
	"members": [{
			"groupMemberId": 1,
			"firstName": "Liam",
			"lastName": "Olivia",
			"img": "images/lorem_ipsum_by_neosh.jpg",
			"post": "Founder",
			"companyName": "Tech-Nique Partners"
		},

		{
			"groupMemberId": 2,
			"firstName": "Mason",
			"lastName": "Olivia",
			"img": "images/lorem_ipsum_by_neosh.jpg",
			"post": "Founder",
			"companyName": "Ambac Financial Group"
		}
	]
}
```

### Fetch Other Group List
```
GET /group/other/list/<count>   // count: Number of other group required

200
{
	"otherGroups": [{
			"groupMemberId": 1,
			"firstName": "Liam",
			"lastName": "Olivia",
			"img": "images/lorem_ipsum_by_neosh.jpg",
			"post": "Founder",
			"companyName": "Tech-Nique Partners"
		},

		{
			"groupMemberId": 2,
			"firstName": "Mason",
			"lastName": "Olivia",
			"img": "images/lorem_ipsum_by_neosh.jpg",
			"post": "Founder",
			"companyName": "Ambac Financial Group"
		}
	]
}
```

### Ask for join group
```
POST /group/other/<other_group_id>/askForJoin

200
{
  "success": true
}
```

### Join group
```
POST /group/other/<other_group_id>/joinGroup/

200
{
  "success": true
}
```
### Join Request Status Changed
```
POST /group/other/<other_group_id>/joinRequest/update/<is_Accepted>   
//is_Accepted: true => Request Accepted else Rejected

200
{
  "success": true
}
```

## 7. Fan Club
### Fetch Fan Club List

```
GET /fanClub/list/<page_no>/<offset>

200
{
	"totalCount": 2,
	"fanClubList": [{
			"fanClubId": 1,
			"fanClubName": "Real Madrid",
			"newPostCount": 10,
			"img": "images/lorem_ipsum_by_neosh.jpg"
		},
		{
			"fanClubId": 2,
			"fanClubName": "Real Madrid",
			"newPostCount": 15,
			"img": "images/lorem_ipsum_by_neosh.jpg"
		}

	]
}

```
###  Create Fan Club

```
POST /fanClub/create
{
	"fanClubName": "PHP",
	"industry": "<industry_id>",
	"about": "",
	"file": {}
}
200
{
  "success": true
}

```

###  Fetch Fan Club Details
```
GET /fanClub/details/<fan_club_id>

200
{
	"fanClubId": 1,
	"fanClubName": "Real Madrid",
	"newPostCount": 10,
	"img": "images/lorem_ipsum_by_neosh.jpg",
	"isAdmin": true,
	"memberCount": 120,
	"createDate": "2016-05-19T12:00:00.000Z"
}

```
####  Leave Fan Club
```
POST /fanClub/<fan_club_id>/leave

200
{
  "success": true
}

```
### Fan Club Inviation sent
```
POST /fanCLub/<fan_club_id>/invitingPeople/<[invite_people_id]>

200

  "success": true
}

```

### Fetch Fan Club Member List
```
GET /fanClub/<fan_club_id>/member/list/<page_no>/<offset>

200
     {
 	"totalCount": 2,
 	"fanClubMemberList": [{
 			"fanClubMemberId": 1,
 			"firstName": "Liam",
 			"lastName": "Olivia",
 			"img": "images/lorem_ipsum_by_neosh.jpg",
 			"post": "Founder",
 			"companyName": "Tech-Nique Partners"
 		},

 		{
 			"fanClubMemberId": 2,
 			"firstName": "Mason",
 			"lastName": "Olivia",
 			"img": "images/lorem_ipsum_by_neosh.jpg",
 			"post": "Founder",
 			"companyName": "Ambac Financial Group"
 		}

 	]
 }

```

### Fetch Other Fan Club List
```
GET /fanClub/other/list/<count>   // Count :- Number of data request

200
{
	"fanClubs": [{
			"fanClubId": 6,
			"fanClubName": "Real Madrid"
		},
		{
			"fanClubId": 7,
			"fanClubName": "Real Madrid"
		}
	]
}

```
### Join fan club
```
POST /fanClub/<fan_club_id>/join

200
{
  "success": true
}

```

## 8. Referral
### Fetch Referral Inbox List
```
GET /referral/<fan_club_id>/inbox/list/<page_no>/<offset>

200
   {
 	"totalCount": 2,
 	"list": [{
 			"referralId": 1,
 			"firstName": "Liam",
 			"lastName": "Olivia",
 			"img": "images/lorem_ipsum_by_neosh.jpg",
 			"post": "Founder",
 			"companyName": "Tech-Nique Partners",
 			"country": "USA",
 			"city": "California",
 			"referralDate": "01-07-2017 10:10:20",
 			"referrelBy": "John Smith"
 		},

 		{
 			"referralId": 2,
 			"firstName": "Mason",
 			"lastName": "Olivia",
 			"img": "images/lorem_ipsum_by_neosh.jpg",
 			"post": "Founder",
 			"companyName": "Ambac Financial Group",
 			"country": "USA",
 			"city": "California",
 			"referralDate": "01-07-2017 10:10:20",
 			"referrelBy": "John Smith"
 		}
 	]
 }
```

### Fetch Referral Sent List

```
GET /referral/<fan_club_id>/sent/list/<page_no>/<offset>

200
    {
 	"totalCount": 2,
 	"list": [{
 			"referralId": 1,
 			"firstName": "Liam",
 			"lastName": "Olivia",
 			"img": "images/lorem_ipsum_by_neosh.jpg",
 			"post": "Founder",
 			"companyName": "Tech-Nique Partners",
 			"country": "USA",
 			"city": "California",
 			"referralDate": "01-07-2017 10:10:20",
 			"referrelBy": "John Smith"
 		},

 		{
 			"referralId": 2,
 			"firstName": "Mason",
 			"lastName": "Olivia",
 			"img": "images/lorem_ipsum_by_neosh.jpg",
 			"post": "Founder",
 			"companyName": "Ambac Financial Group",
 			"country": "USA",
 			"city": "California",
 			"referralDate": "01-07-2017 10:10:20",
 			"referrelBy": "John Smith"
 		}
 	]
 }
```

### Refer Connection

```
POST /referral/refer/connection
{
	"referToConnection": [1, 200, 305],
	"referConnection": [125, 178]
}

200
{
  "success": true
}

```

## 9. People You May Know

### Fetch People You May Know list

```
GET /peopleYouMayKnow/list/<count> // Count :- No of data request

200
{
 "list":[{
     	"peopleId": 1,
 		"name": "Tom Colbie",
 		"img": "images/lorem_ipsum_by_neosh.jpg",
 		"post": "Technical Consultant",
 		"companyName": "myjob.com"
 	},
 	{
 		"peopleId": 2,
 		"name": "Jacob Colbie",
 		"img": "images/lorem_ipsum_by_neosh.jpg",
 		"post": "Technical Head",
 		"companyName": "myjob.com"
 	}
 ]
}

```

### Connect to People You May Know

```
GET /peopleYouMayKnow/connect/<people_id> 

200
{
  "success": true
}


```


## 10. Search


### Skills

```
GET /search/skills/<search_term> 

200
{
    "skills":[
    {"id": 1, "name": "Javascript"},
    {"id": 4, "name": "Angular JS"},
    {"id": 5, "name": "React JS"},
    {"id": 8, "name": "Jquery"},
    {"id": 81, "name": "Java"},
    {"id": 585, "name": "Hibernate"}
 ]
}

```

### Keyword

```
GET /search/keyword/<search_term>

200
{
	"result": [{
		"keyword_id": 1,
		"keywod": "Six Sigma"
	}, {
		"keyword_id": 23,
		"keywod": "Sixteen"
	}]
}

```
### Location

```
GET /search/location/<search_term>

200
{
	"location": [{
		"keyword_id": 1,
		"keywod": "Indore"
	}, {
		"keyword_id": 23,
		"keywod": "Indonesia"
	}]
}

```
### Company

```
GET /search/company/<search_term>

200
  {
	  "companies": [{
		  "keyword_id": 1,
		  "keywod": "47 Billion technology pvt ltd"
	  }, {
		  "keyword_id": 23,
		  "keywod": "Tech mahindra"
	  }]
  }

```


### Invite People 
```
GET /search/invitePeople/<search_term>

200
{
	"peoples": [{
		"id": 1,
		"name": "James"
	}, {
		"id": 2,
		"name": "Jacob"
	}]
}

```

## 11. Common API

### Fetch Industry List
```
GET /industryList

200
{
  "list":[
      { 
          "industry_id":123,
          "industry_name":"Animation"
      }
  ]
}

```