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
POST /users
```JavaScript
{
   "User": {
      "email" : "djpeck@iupui.edu",
      "username": "djpeck",
      "password": "DennisNedry",
      "job_title": "Software Engineer"
   }
}
```
Response
```JavaScript
[
    {
       "_id": "581383291e2ec40a94b1f5a3",
       "email" : "djpeck@iupui.edu",
       "username": "djpeck",
       "password": "DennisNedry",
       "job_title": "Software Engineer"
    }
]
```
PUT /users/:userId
```JavaScript
{
   "User": {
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
   "_id": "581383291e2ec40a94b1f5a3",
   "email" : "djpeck@iupui.edu",
   "username": "djpeck",
   "password": "DennisNedry",
   "job_title": "Software Engineer"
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
POST /gatekeeper/v1/oauth2/token
```JavaScript
{
  "grant_type": "client_credentials",
  "client_id": "id",
  "client_secret": "secret"
}
```
**Note:** grant_type is set to "client_credentials" for retrieving client access_tokens (the admin and user portals are clients), and grant_type is set to "password" for retrieving user access_tokens.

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