# REST API
## Table of Contents
1. [/mail](#/mail)
2. [/db](#/db)
    1. [User Related](#userrelated)
    2. [Form Related](#formrelated)
    3. [Question Set Related](#qsetrelated)
3. [/](#/)


## /mail <a name="/mail"></a>

#### POST /mail/verifyFormAccess
Requires:
- mailID
- secret
- userID

## /db <a name="/db"></a>
### User Related <a name="userrelated"></a>
#### GET /db/users
Lists all users in the database.  
Requires:
- Nothing at the moment

#### PUT /db/updateUser
Updates a user in the database.  
Requires:
- _id
- fname (first name)
- lname (last name)
- number (student/staff number)
- isIT

#### PUT /db/removeUser
Removes a user in the database.  
Requires:
- _id

### Form Related <a name="formrelated"></a>
#### POST /db/form/
Create a new submission.  
Requires:
- owner
- questionSet (ref)
- answers

#### GET /db/form/
Lists all forms.  
Requires:
- Nothing at the moment

### Question Set Related <a name="qsetrelated"></a>
#### POST /db/questionSet/
Adds a question set.  
Requires:
- questionList

#### GET /db/questionSet/
Gets all question sets.  
Requires:
- Nothing at the moment

#### GET /db/questionSet/latest  
Gets latest question set.  
Requires:
- Nothing at the moment

#### GET /db/questionSet/:id
Gets question set with matching id.  
Requires:
- _id

## / <a name="/"></a>

#### GET /
Get's homepage

### Account Related
#### POST /register
requires:
- fname (first name)
- lname (last name)
- number (student/staff number)
- password

#### POST /authenticate
requires:
- number (student/staff number)
- password