Documentation of REST API request and response.

## Login

**URL:** /login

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
    "message": "Please enter valid email and password!"
  }
}
</pre>



## Registration
**URL:** /register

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
    "message": "Email already existed!"
  }
}
</pre>


## Post
**URL:** /post

**Method:** POST

**Request:**
<pre>
email

text/image source url
</pre>

**Response:**

Successful post
<pre>
{
  "success": true,
  "post": "text/image url"
}
</pre>

Failed post
<pre>
{
  "success": false,
  "error": {
    "code": 102,
    "message": "unknown error!"
  }
}
</pre>


## Add Friend
**URL:** /add_friend

**Method:** POST

**Request:**
<pre>
email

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


##Notification
**URL:** /notification

**Method:** GET

**Request:**
<pre>
email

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


##Friend suggestion
**URL:** /friend_suggestion

**Method:** GET

**Request:**
<pre>
email

id
</pre>

**Response:**
Friend suggestion success
<pre>
{
  "success": "true",
   "friends": {
    "contacts": [
        { "id": "",
          "name": "",
          "email": "",
                },
        { "id": "",
          "name": " ",
          "email": "",
                },]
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


##Posted Comments
**URL:** /posted_comments

**Method:** GET

**Request:**
<pre>
id

posted_id

comment
</pre>

**Response:**
Success posted comment
<pre>
{
  "success": "true",
  "message": "your post successfully posted"
 }
</pre>

Failed posted comment
<pre>
{
  "success": "false",
  "error":  {
    "code": "103",
    "message": "unknown error!"
  }
 }

</pre>

##Friends List
**URL:** /friends_list

**Method:** GET

**Request:**
<pre>
id:

email
</pre>
**Response:**
<pre>
Success friends list
{
  "success": "true",
   "friends": {
    "contacts": [
        { "id": "",
          "name": "",
          "email": "",
                },
        { "id": "",
          "name": " ",
          "email": "",
                },]
     }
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