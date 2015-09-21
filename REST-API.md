Documentation of REST API request and response.

## Login

**URL:** /user/login

**Method:** POST

**Request:**
<pre>
email

password
</pre>

**Response:**

Successful login
<pre>
{
  "success": true,
  "profile": {
    "email": "satish.tamada@gmail.com",
    "dob": "2015-07-07T13:27:51.962Z",
    "gender": "m",
    "apikey": "c4f615c2796c42aa8b2435cc61c0772c"
    "created_at": "2015-07-07T13:27:51.962Z"
  },
  "error": "null"
}
</pre>

Failed login
<pre>
{
  "success": false,
  "error": {
    "code": 101,
    "message": "Please enter valid email and password!"
  }
}
</pre>


## Registration
**URL:** /user/register

**Method:** POST

**Request:**
<pre>
name

email

password

dob

gender
</pre>

**Response:**

Successful login
<pre>
{
  "success": true,
  "profile": {
    "email": "satish.tamada@gmail.com",
    "dob": "2015-07-07T13:27:51.962Z",
    "gender": "m",
    "apikey": "5ced05462a1b47259ff58bb36b35cc90"
    "created_at": "2015-07-07T13:27:51.962Z"
  },
  "error": "null"
}
</pre>

Failed login
<pre>
{
  "success": false,
  "error": {
    "code": 100,
    "message": "Email already existed!"
  }
}
</pre>


## Post
**URL:** /feed/create

**Method:** POST

**Request:**
<pre>
id

text

image 
</pre>

**Response:**

Successful post
<pre>
{
  "success": true,
  "by": "Ravi Tamada",
  "post": {
    "id": 100,
    "text": "Meeting my old friends",
    "image": "http://localhost:8080/facebook_rest/image/imagname.png",
    "width": 500,
    "height": 340,
    "created_at": "2015-07-07T13:27:51.962Z"
  }
}
</pre>

Failed post
<pre>
{
  "success": false,
  "error": {
    "code": 111,
    "message": "unknown error!"
  }
}
</pre>


##Friends List
Getting list of friends of logged in user

**URL:** /friends_list

**Method:** GET

**Request:**
<pre>

id:

</pre>
**Response:**
<pre>
Success friends list
{
  "success": "true",
   "friends": [{ "id": "",
               "name": ""
                },
               { "id": "",
                 "name": " ",
                },
               ]
}
</pre>

Failed friends list
<pre>
{
  "success": false,
  "error": {
    "code": 100,
    "message": "Please enter valid email and password!"
  }
}
</pre>


## Add Friend
**URL:** friend/add_friend

**Method:** POST

**Request:**
<pre>
id

friend_suggestion_id
</pre>

**Response:**
Add friend successful
<pre>
{
  "success": "true",
  "message": "your request sent"
}
</pre>

Add friend failed
<pre>
{
  "success": "false",
  "error": {
    "code": "101",
    "message": "already existed!"
  }
}
</pre>


##Friend suggestion
**URL:** /friend_suggestion

**Method:** GET

**Request:**
<pre>

id

</pre>

**Response:**
Friend suggestion success
<pre>
{
  "success": "true",
  "friends": { 
               "id": "",
               "name": "",
             }
}
</pre>

Friend suggestion fail
<pre>
{
  "success": "false",
  "error": {
    "code": "102",
    "message": "No friends available!"
  }
}
</pre>

## Add Friend
**URL:** friend/add_friend

**Method:** POST

**Request:**
<pre>
id

friend_suggestion_id
</pre>

**Response:**
Add friend successful
<pre>
{
  "success": "true",
  "message": "your request sent"
}
</pre>

Add friend failed
<pre>
{
  "success": "false",
  "error": {
    "code": "101",
    "message": "already existed!"
  }
}
</pre>


##Friend requests
**URL:** /friend_requests

**Method:** GET

**Request:**
<pre>

id

</pre>

**Response:**
Friend requests success
<pre>
{
  "success": "true",
 "friends": [
        {
            "username": "AndriodHive",
            "id": 141,
            "profile_image": "http://192.168.0.102:8080/facebook_rest/images/profileImages/20150920035524.jpg"
        }
    ]
}
</pre>

Friend requests fail
<pre>
{
  "success": "true",
  "friends": []
}
</pre>

##Notification
**URL:** /notification

**Method:** GET

**Request:**
<pre>
id

</pre>

**Response:**
Success notification
<pre>
{
  "success": "true",
  "Likes": "likes_count"
  "Requests": "requests_count"
}
</pre>

Failed notification
<pre>
{
  "success": "false",
  "error": {
    "code": "100",
    "message": "Please enter valid email and password!"
  }
}
</pre>


##Comments
Getting comments of a feed post.

**URL:** post/comments

**Method:** GET

**Request:**
<pre>

post_id

</pre>

**Response:**
Success comment
<pre>
{
  "success": true,
  "comments": [
    {
      "id": 0,
      "user_id": 0,
      "username": "satish",
      "comment": "Nice post",
      "created_at": "2015-07-11T17:37:34.775Z"
    },
    {
      "id": 0,
      "user_id": 0,
      "username": "satish",
      "comment": "Nice post",
      "created_at": "2015-07-11T17:37:34.776Z"
    },
    {
      "id": 0,
      "user_id": 0,
      "username": "satish",
      "comment": "Nice post",
      "created_at": "2015-07-11T17:37:34.777Z"
    }
  ]
}
</pre>

Failed  comment
<pre>
{
  "success": "false",
  "error":  {
    "code": "103",
    "message": "no comments on your post"
  }
 }

</pre>


##Likes
Getting likes of a feed post.

**URL:** post/like

**Method:** GET

**Request:**
<pre>

post_id

</pre>

**Response:**
Success likes
<pre>
{
  "success": true,
  "no_likes":0,
  "liked_by": [
    {
      "username": "satish",
      "created_at": "2015-07-11T17:37:34.775Z"
    },
    {
      "username": "satish",
      "created_at": "2015-07-11T17:37:34.775Z"
    },
    {
      "username": "satish",
      "created_at": "2015-07-11T17:37:34.775Z"
    }
  ]
}
</pre>

Failed  likes
<pre>
{
  "success": "false",
  "error":  {
    "code": "104",
    "no_of_like": ""
  }
 }

</pre>