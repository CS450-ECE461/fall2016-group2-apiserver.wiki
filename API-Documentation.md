# API Documentation
This document will provide the backend apiserver's interface.

### Users
#### Routes
| type   |     route      | method | Authenticated |
|--------|----------------|--------|---------------|
| POST   | /users         | create |     true      |
| GET    | /users         | getAll |     true      |
| GET    | /users/:userId | getOne |     true      |
| PUT    | /users/:userId | update |     true      |
| DELETE | /users/:userId | delete |     true      |

#### Headers
|      key     |           value            |
|--------------|----------------------------|
| Authorization|  "bearer " + access_token  |

#### Format
GET / users
Response
```JavaScript
{
  "users": [
    {
      "_id": "5814efa0bc7a3a0cab87354f",
      "email": "djpeck@iupui.edu",
      "username": "djpeck",
      "password": "DennisNedry",
      "job_title": "Software Engineer"
    }
  ]
}
```
GET /users/:userId

route: /users/5814efa0bc7a3a0cab87354f

Response
```JavaScript
{
  "user": {
    "_id": "5814efa0bc7a3a0cab87354f",
    "email": "djpeck@iupui.edu",
    "username": "djpeck",
    "password": "DennisNedry",
    "job_title": "Software Engineer"
  }
}
```
POST /users
```JavaScript
{
   "user": {
      "email" : "djpeck@iupui.edu",
      "username": "djpeck",
      "password": "DennisNedry",
      "job_title": "Software Engineer"
   }
}
```
Response
```JavaScript
{
  "user": {
    "email": "djpeck@iupui.edu",
    "username": "djpeck",
    "password": "DennisNedry",
    "job_title": "Software Engineer",
    "_id": "5819e4595c6985167dddcb7d"
  }
}
```
PUT /users/:userId

route: /users/5819e4595c6985167dddcb7d

```JavaScript
{
   "user": {
      "email" : "djpeck@iupui.edu",
      "username": "djpeck",
      "password": "DennisNedry",
      "job_title": "Project Manager"
   }
}
```
Response
```JavaScript
{
  "user": {
    "_id": "5819e4595c6985167dddcb7d",
    "email": "djpeck@iupui.edu",
    "username": "djpeck",
    "password": "DennisNedry",
    "job_title": "Project Manager"
  }
}
```

### Gatekeeper
#### Major Routes
| type   |            route             |   method   |     Authenticated     |
|--------|------------------------------|------------|-----------------------|
| POST   | /gatekeeper/v1/accounts      |   create   | requires client role  |
| POST   | /gatekeeper/v1/oauth2/token  | issueToken | requires client token |
| POST   | /gatekeeper/v1/oauth2/logout | logoutUser | requires user token   |

**Note:** /gatekeeper/v1/accounts has all of the basic crud routes for interacting with Users.

#### Headers
|      key     |           value            |
|--------------|----------------------------|
| Authorization|  "bearer " + access_token  |

#### Format
POST /gatekeeper/v1/accounts
```JavaScript
{
	"email": "djpeck@iupui.edu",
	"username": "djpeck",
	"password": "DenisNedry"
}
```
Response
```JavaScript
{
  "account": {
    "_id": "5818d7dca7a6f504699d52ea"
  }
}
```
POST /gatekeeper/v1/oauth2/token for client access_token
```JavaScript
{
  "grant_type": "client_credentials",
  "client_id": "id",
  "client_secret": "secret"
}
```
**Note:** grant_type is set to "client_credentials" for retrieving client access_tokens (the admin and user portals are clients)

POST /gatekeeper/v1/oauth2/token for user access_token
```JavaScript
{
  "grant_type" : "password",
  "username" : "djpeck",
  "password": "DennisNedry",
  "client_id": "id"
}
```

Response
```JavaScript
{
  "token_type": "Bearer",
  "access_token": "token"
}
```
POST /gatekeeper/v1/oauth2/logout

**Note:** there is no request body for logout.

Response
```
true
```