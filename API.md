# Schedules

## Get all schedules

Returns all the schedules.

Require Authentication: false

Request

Method: GET
URL: /api/schedules
Body: none
Successful Response

Status Code: 200

Headers:

Content-Type: application/json
Body:

```json
{
  "Schedules": [
    {
      "id": 1,
      "start_time": "1:00",
      "end_time": "8:00",
      "date": "01-20-2024",
      "user_id": 2,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36",
    }
  ]
}
```
## Get schedule by id

Returns schedule for the id given

Require Authentication: false

Request

Method: GET
URL: /api/schedules/:id
Body: none
Successful Response

Status Code: 200

Headers:

Content-Type: application/json
Body:
```json
{
"Schedule": [
  {
      "id": 1,
      "start_time": "1:00",
      "end_time": "8:00",
      "date": "01-20-2024",
      "user_id": 2,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36",
    }
]
}
```
## Create a Schedule

Creates and returns a new Schedule.

Require Authentication: true

Request

Method: POST
URL: /api/schedules
Headers:

Content-Type: application/json
Body:
```json
{
      "id": 1,
      "start_time": "1:00",
      "end_time": "8:00",
      "date": "01-20-2024",
      "user_id": 2,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36",
    }
```
Successful Response

Status Code: 201

Headers:

Content-Type: application/json
Body:
```json
{
      "id": 1,
      "start_time": "1:00",
      "end_time": "8:00",
      "date": "01-20-2024",
      "user_id": 2,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36",
    }
```
Error Response: Body validation error

Status Code: 400

Headers:

Content-Type: application/json
Body:
```json
{
  "message": "Bad Request",
  "errors": {
    "date": "Schedule date is required"
    "start_time": "start time is required"
    "end_time": "end time is required"
    "user_id": "user id is required"
  }
}
```
##. Update a schedule

Updates and returns an existing schedule.

Require Authentication: true

Require proper authorization: schedule can only be changed by supervisor

Request

Method: PUT
URL: /api/schedules/:scheduleId
Headers:

Content-Type: application/json
Body:
```json
{
      "id": 1,
      "start_time": "1:00",
      "end_time": "8:00",
      "date": "01-20-2024",
      "user_id": 2,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36",
    } 
```
Successful Response

Status Code: 200

Headers:

Content-Type: application/json
Body:
```json 
{
      "id": 1,
      "start_time": "1:00",
      "end_time": "8:00",
      "date": "01-20-2024",
      "user_id": 2,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36",
    }
```
Error Response: Body validation error

Status Code: 400

Headers:

Content-Type: application/json
Body:
```json
{
  "message": "Bad Request",
  "errors": {
    "date": "Schedule date is required"
    "start_time": "start time is required"
    "end_time": "end time is required"
    "user_id": "user id is required"
  }
}
```
Error response: Couldn't find a Schedule with the specified id

Status Code: 404

Headers:

Content-Type: application/json
Body:
```json
{
  "message": "Scheduled shift couldn't be found"
}
```
## Delete a Schedule

Deletes an existing schedule.

Require Authentication: true

Require proper authorization:  Shift can only be changed by supervisor
Request

Method: DELETE
URL: /api/schedules/:shiftId
Body: none
Successful Response

Status Code: 200

Headers:

Content-Type: application/json
Body:
```json
{
      "id": 1,
      "start_time": "1:00",
      "end_time": "8:00",
      "date": "01-20-2024",
      "user_id": 2,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36",
    }
```
Error response: Couldn't find a schedule with the specified id

Status Code: 404

Headers:

Content-Type: application/json
Body:
```json
{
  "message": "scheduled shift couldn't be found"
}
```
# comments

## Read all comments of the Current schedule

Returns all the comments written for the current product.

Require Authentication: true

Require proper authorization:  comments can only be seen by the supervisor or the employee that wrote it

Request

Method: GET
URL: /api/schedule/:scheduleId/comments
Body: none
Successful Response

Status Code: 200

Headers:

Content-Type: application/json
Body:
```json
{
  "Comments": [
    {
      "id": 1,
      "body": "I cant work til 3",
      "user_id": 1,
      "schedule_id": 4,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36" ,
      "User": {
        "id": 1,
        "username": "Jane234"
      }
    }
  ]
}
```
Error response: Couldn't find a scheduled shift with the specified id

Status Code: 404

Headers:

Content-Type: application/json
Body:
```json
{
  "message": "Scheduled shift couldn't be found"
}
```
## Create a comment for a schedule based on the schedules id

Create and return a new comment for a schedule specified by id.

Require Authentication: true

Request

Method: POST
URL: /api/schedules/:scheduleId/comments
Headers:

Content-Type: application/json
Body:
```json
{
  "body": "I can only work past 2",
}
```
Successful Response

Status Code: 201

Headers:

Content-Type: application/json
Body:
```json
{
  "id": 1,
  "body": 'I can only work past 2',
  "userId": 1,
  "scheduleId": 3,
  "createdAt": "2021-11-19 20:39:36",
  "updatedAt": "2021-11-19 20:39:36"
}
```
Error Response: Body validation errors

Status Code: 400

Headers:

Content-Type: application/json
Body:
```json
{
  "message": "Bad Request",
  "errors": {
    "body": "body text is required",
   
  }
}
```
Error response: Couldn't find a schedule with the specified id

Status Code: 404

Headers:

Content-Type: application/json
Body:
```json
{
  "message": "schedule couldn't be found"
}
```
## Edit a Comment

Update and return an existing comment.

Require Authentication: true

Require proper authorization: Comment must belong to the current user

Request

Method: PUT
URL: /api/comments/:commentId
Headers:

Content-Type: application/json
Body:
```json
{
  "body": "I cant work this day",
}
```
Successful Response

Status Code: 200

Headers:

Content-Type: application/json
Body:
```json
{
  "id": 1,
  "body": 'I can only work past 2',
  "userId": 1,
  "scheduleId": 3,
  "createdAt": "2021-11-19 20:39:36",
  "updatedAt": "2021-11-19 20:39:36"
}
```
Error Response: Body validation errors

Status Code: 400

Headers:

Content-Type: application/json
Body:
```json
{
  "message": "Bad Request",
  "errors": {
    "body": "body text is required",
  }
}
```
Error response: Couldn't find a Comment with the specified id

Status Code: 404

Headers:

Content-Type: application/json
Body:
```json
{
  "message": "Comment couldn't be found"
}
```
## Delete a Comment

Delete an existing comment.

Require Authentication: true

Require proper authorization: Comment must belong to the current user

Request

Method: DELETE
URL: /api/comments/:commentId
Body: none
Successful Response

Status Code: 200

Headers:

Content-Type: application/json
Body:

```json
  {
  "id": 1,
  "body": 'I can only work past 2',
  "userId": 1,
  "scheduleId": 3,
  "createdAt": "2021-11-19 20:39:36",
  "updatedAt": "2021-11-19 20:39:36"
}
```

Error response: Couldn't find a Comment with the specified id

Status Code: 404

Headers:

Content-Type: application/json
Body:
```json
{
  "message": "Comment couldn't be found"
}
```