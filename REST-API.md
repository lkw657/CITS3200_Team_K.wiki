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
Verifies if link is valid and adds form to user.  
Requires:
- mailID
- secret
- userID

## /db <a name="/db"></a>
### User Related <a name="userrelated"></a>
#### GET /db/users
Lists all users in the database.  
Requires:
- IT Permissions (Cookie)

#### PUT /db/updateUser
Updates a user in the database.  
Requires:
- _id
- fname (first name)
- lname (last name)
- number (student/staff number)
- IT Permissions (Cookie)

#### PUT /db/removeUser
Removes a user in the database.  
Requires:
- _id
- IT Permissions (Cookie)

### Form Related <a name="formrelated"></a>
#### POST /db/newSubmission
Create a new submission.  
Requires:
- qset_id
- answers
- submitter
- school

#### GET /db/form/
Lists all forms.  
Requires:
- Nothing at the moment

#### GET /db/form/:id
Lists form with matching id.  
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
Gets question set with latest version.  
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
Registers a new user.  
Requires:
- fname (first name)
- lname (last name)
- number (student/staff number)
- password

#### POST /authenticate
Authenticates a login request.  
Requires:
- number (student/staff number)
- password