Welcome to the facebook_rest wiki!
## Home

**URL:** /user/home

**Method:** get

**Request:**
<pre>
id

</pre>

**Response:**

Successful home
<pre>
{
  "success": true,
  "posts":[{
    "name": "satishtamada",
    "text":"feel amazing",
    "image": "image url",
    "apikey": "c4f615c2796c42aa8b2435cc61c0772c"
    "created_at": "2015-07-07T13:27:51.962Z"
  },{
   "name": "ravi tamada",
    "text":"feel amazing",
    "image": "image url",
    "apikey": "c4f615c2796c42aa8b2435cc61c0772c"
    "created_at": "2015-07-07T13:27:51.962Z"
  },..]
  "error": "null"
}
</pre>

Failed home
<pre>
{
  "success": false,
  "error": {
    "code": 101,
    "message": "server busy"
  }
}
</pre>
