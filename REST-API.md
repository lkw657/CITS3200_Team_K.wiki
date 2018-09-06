# REST API

## /mail

#### POST /mail/verifyFormAccess
Requires:
- mailID
- secret
- userID

## /db
### User Related
#### POST db/user/create
Requires:
- role
- name
- email
- number
- password
### Form Related
#### POST db/form/create
Requires:
- owner
- questionSet (ref)

### Question Set Related
#### POST db/questionSet/create
Requires:
- questionList


## /

#### GET /
Get's homepage