# API Documentation
This document will provide the backend apiserver's interface.

### Authentication
All authenticated routes (/v1/...) require the Authorization header.
#### Headers
|      key     |           value            |
|--------------|----------------------------|
| Authorization|  "bearer " + access_token  |

### Users
#### Non Admin Routes
| type   |     route          | method | Authenticated |
|--------|--------------------|--------|---------------|
| GET    | /v1/users          | getAll |     true      |
| GET    | /v1/users/:user_id | getOne |     true      |
| PUT    | /v1/users/:user_id | update |     true      |

#### Admin Routes
| type   |         route            | method | Authenticated |
|--------|--------------------------|--------|---------------|
| POST   | /v1/admin/users          | create |     true      |
| GET    | /v1/admin/users          | getAll |     true      |
| GET    | /v1/admin/users/:user_id | getOne |     true      |
| PUT    | /v1/admin/users/:user_id | update |     true      |
| DELETE | /v1/admin/users/:user_id | delete |     true      |

#### Format
GET /v1/users
Response
```JavaScript
{
  "users": [
    {
      "_id": "5814efa0bc7a3a0cab87354f",
      "email": "djpeck@iupui.edu",
      "username": "djpeck",
      "password": "DennisNedry",
      "job_title": "Software Engineer",
      "role": "user"
    }
  ]
}
```
GET /v1/users/:user_id

route: /v1/users/5814efa0bc7a3a0cab87354f

Response
```JavaScript
{
  "user": {
    "_id": "5814efa0bc7a3a0cab87354f",
    "email": "djpeck@iupui.edu",
    "username": "djpeck",
    "password": "DennisNedry",
    "job_title": "Software Engineer",
    "role": "user"
  }
}
```
POST /v1/admin/users
```JavaScript
{
   "user": {
      "email" : "djpeck@iupui.edu",
      "username": "djpeck",
      "password": "DennisNedry",
      "job_title": "Software Engineer",
      "role": "user"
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
    "role": "user",
    "_id": "5819e4595c6985167dddcb7d"
  }
}
```
PUT /v1/users/:user_id

route: /v1/users/5819e4595c6985167dddcb7d

```JavaScript
{
   "user": {
      "email" : "djpeck@iupui.edu",
      "username": "djpeck",
      "password": "DennisNedry",
      "job_title": "Project Manager"
      "role": "user"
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
    "role": "user"
  }
}
```

DELETE /v1/admin/users/:user_id

Response

true or false

### Login
#### Non Admin Routes

| type   |     route         | method | Authenticated |
|--------|-------------------|--------|---------------|
| POST   | /login            | login  |     false     |

#### Admin Routes

| type   |     route         | method | Authenticated |
|--------|-------------------|--------|---------------|
| POST   | /admin/login      | login  |     false     |

#### Format
POST /login
```JavaScript
{
	"username": "djpeck",
	"password": "DenisNedry"
}
```
Response
```JavaScript
{
  "token": "token"
}
```
POST /admin/login
```JavaScript
{
	"username": "adminUsername",
	"password": "password"
}
```
Response
```JavaScript
{
  "token": "token"
}
```

### Organizations
#### Non Admin Routes
| type   |                route      | method | Authenticated |
|--------|---------------------------|--------|---------------|
| GET    | /v1/organizations         | getAll |     true      |
| GET    | /v1/organizations/:org_id | getOne |     true      |
| PUT    | /v1/organizations/:org_id | update |     true      |

#### Admin Routes
| type   |              route              | method | Authenticated |
|--------|---------------------------------|--------|---------------|
| POST   | /v1/admin/organizations         | create |     true      |
| GET    | /v1/admin/organizations         | getAll |     true      |
| GET    | /v1/admin/organizations/:org_id | getOne |     true      |
| PUT    | /v1/admin/organizations/:org_id | update |     true      |
| DELETE | /v1/admin/organizations/:org_id | delete |     true      |

#### Format
GET /v1/organizations

Response
```JavaScript
{
  "organizations": [
    {
      "_id": "5814efa0bc7a3a0cab87354f",
      "name": "test-org",
      "location": "Indianapolis, IN",
      "website": "www.test-org.org",
      "industry": "testing"
    }
  ]
}
```
GET /v1/organizations/:org_id

route: /v1/organizations/5814efa0bc7a3a0cab87354f

Response
```JavaScript
{
  {
     "_id": "5814efa0bc7a3a0cab87354f",
     "name": "test-org",
     "location": "Indianapolis, IN",
     "website": "www.test-org.org",
     "industry": "testing"
  }
}
```
POST /v1/admin/organizations
```JavaScript
{
   "organization": {
     "name": "test-org",
     "location": "Indianapolis, IN",
     "website": "www.test-org.org",
     "industry": "testing"
   }
}
```
Response
```JavaScript
{
   "organization": {
     "_id": "5814efa0bc7a3a0cab87354f",
     "name": "test-org",
     "location": "Indianapolis, IN",
     "website": "www.test-org.org",
     "industry": "testing"
   }
}
```
PUT /v1/organizations/:org_id

route: /v1/organizations/5814efa0bc7a3a0cab87354f

```JavaScript
{
   "organization": {
     "name": "test-org",
     "location": "Indianapolis, IN",
     "website": "www.test-org.org",
     "industry": "testing"
   }
}
```
Response
```JavaScript
{
   "organization": {
     "_id": "5814efa0bc7a3a0cab87354f",
     "name": "test-org",
     "location": "Indianapolis, IN",
     "website": "www.test-org.org",
     "industry": "testing"
   }
}
```

DELETE /v1/admin/organizations/:org_id

route: /v1/admin/organizations/5814efa0bc7a3a0cab87354f

Response

true or false
