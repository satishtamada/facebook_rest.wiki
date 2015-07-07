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