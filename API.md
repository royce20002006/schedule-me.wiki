# Schedule Me


## Schedule

### Get all Schedules

Returns all the Schedules.

* Require Authentication: false
* Request
  <!--!!START SILENT -->
  * Method: GET
  * URL: /api/schedules
  <!--!!END -->
  <!--!!ADD -->
  <!-- * Method: ? -->
  <!-- * URL: ? -->
  <!--!!END_ADD -->
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Schedules": [
        {
          "id": 1,
          "day": "2021-11-19 20:39:36",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          Shifts: [
            {
             "id": 1,
             "startTime": "10:30",
             "endTime": "15:30",
             "userId": 1,
             "createdAt": "2021-11-19 20:39:36",
             "updatedAt": "2021-11-19 20:39:36"
            }
           ]
        }
      ]
    }
    ```

### Create a Schedule

Creates and returns a new Schedule.

* Require Authentication: true
* Request
  <!--!!START SILENT -->
  * Method: POST
  * URL: /api/schedules
  <!--!!END -->
  <!--!!ADD -->
  <!-- * Method: ? -->
  <!-- * URL: ? -->
  <!--!!END_ADD -->
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "day":  "2021-11-19"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
       "id": 1,
       "day": "2021-11-19 20:39:36",
       "createdAt": "2021-11-19 20:39:36",
       "updatedAt": "2021-11-19 20:39:36",
         
    }
    ```



* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "day": "day is required"
        "day": "day cannot be in the past"
      }
    }
    ```

## Shifts

### Get all Shifts based on schedule id

Returns all the Shifts based on the schedules id.

* Require Authentication: false
* Request
  <!--!!START SILENT -->
  * Method: GET
  * URL: /api/schedules/:scheduleId/shifts
  <!--!!END -->
  <!--!!ADD -->
  <!-- * Method: ? -->
  <!-- * URL: ? -->
  <!--!!END_ADD -->
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
          Shifts: [
            {
             "id": 1,
             "startTime": "10:30",
             "endTime": "15:30",
             "userId": 1,
             "createdAt": "2021-11-19 20:39:36",
             "updatedAt": "2021-11-19 20:39:36"
            }
            User: [
              {
               "firstName": "Jane",
               "lastName": "Doe"
              }
             }
           ]
        
      
    }
    ```

### Create a Shift

Creates and returns a new shift based on schedule id.

* Require Authentication: true
* Request
  <!--!!START SILENT -->
  * Method: POST
  * URL: /api/schedules/:scheduleId/shifts
  <!--!!END -->
  <!--!!ADD -->
  <!-- * Method: ? -->
  <!-- * URL: ? -->
  <!--!!END_ADD -->
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "startTime": "10:30",
        "endTime": "15:30",
        "userId": 1
      
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
     {
        "id": 1,
        "startTime": "10:30",
        "endTime": "15:30",
        "userId": 1,
        "createdAt": "2021-11-19 20:39:36",
        "updatedAt": "2021-11-19 20:39:36"
      
    }
    ```



* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "startTime": "Start Time is required"
        "EndTime": "End Time is required"
        "startTime": Start time cannot be on or after EndTime
      }
    }
    ```

### Update a Shift

Updates and returns an existing shift.

* Require Authentication: true
* Require proper authorization: Product must belong to the current user
* Request
  <!--!!START SILENT -->
  * Method: PUT
  * URL: /api/shift/:shiftId
  <!--!!END -->
  <!--!!ADD -->
  <!-- * Method: ? -->
  <!-- * URL: ? -->
  <!--!!END_ADD -->
  * Headers:
    * Content-Type: application/json
  * Body:

   ```json
    {
        "startTime": "10:30",
        "endTime": "15:30",
        "userId": 1
      
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

   ```json
     {
        "id": 1,
        "startTime": "10:30",
        "endTime": "15:30",
        "userId": 1,
        "createdAt": "2021-11-19 20:39:36",
        "updatedAt": "2021-11-19 20:39:36"
      
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "startTime": "Start Time is required"
        "EndTime": "End Time is required"
        "startTime": Start time cannot be on or after EndTime
      }
    }
    ```

* Error response: Couldn't find a shift with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Shift couldn't be found"
    }
    ```

### Delete a Shift

Deletes an existing product.

* Require Authentication: true
* Require proper authorization: Only the supervisor can change the shift
* Request
  <!--!!START SILENT -->
  * Method: DELETE
  * URL: /api/shift/:shiftId
  <!--!!END -->
  <!--!!ADD -->
  <!-- * Method: ? -->
  <!-- * URL: ? -->
  <!--!!END_ADD -->
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
     {
        "id": 1,
        "startTime": "10:30",
        "endTime": "15:30",
        "userId": 1,
        "createdAt": "2021-11-19 20:39:36",
        "updatedAt": "2021-11-19 20:39:36"
      
    }
    ```

* Error response: Couldn't find a Shift with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Shift couldn't be found"
    }
    ```

## Comments

### Read all Comments of the Current Shift

Returns all the comments written for the current shift.

* Require Authentication: true
* Request
  <!--!!START SILENT -->
  * Method: GET
  * URL: /api/shift/:shiftId/comments
  <!--!!END -->
  <!--!!ADD -->
  <!-- * Method: ? -->
  <!-- * URL: ? -->
  <!--!!END_ADD -->
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "comments": [
        {
          "id": 1,
          "body": "I cant work on this day!",
          "userId": 1,
          "shiftId": 1,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36" ,
          "User": {
            "id": 1,
            "firstName": "Cobie"
            "lastName": "Mel"
          }
        }
      ]
    }
    ```
* Error response: Couldn't find a Shift with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Shift couldn't be found"
    }
    ```
### Create a Comment for a Shift based on the Shift's id

Create and return a new comment for a shift specified by id.

* Require Authentication: true
* Request
  <!--!!START SILENT -->
  * Method: POST
  * URL: /api/shift/:shiftId/comments
  <!--!!END -->
  <!--!!ADD -->
  <!-- * Method: ? -->
  <!-- * URL: ? -->
  <!--!!END_ADD -->
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "body": "I have a doctors appointment this day",
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
   {
          "id": 1,
          "body": "I have a doctors appointment this day",
          "userId": 1,
          "shiftId": 1,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36" 
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "body": "Body text is required"
        
      }
    }
    ```

* Error response: Couldn't find a Shift with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Shift couldn't be found"
    }
    ```

### Edit a Comment

Update and return an existing comment.

* Require Authentication: true
* Require proper authorization: Comment must belong to the current user
* Request
  <!--!!START SILENT -->
  * Method: PUT
  * URL: /api/comments/:commentId
  <!--!!END -->
  <!--!!ADD -->
  <!-- * Method: ? -->
  <!-- * URL: ? -->
  <!--!!END_ADD -->
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "comment": "I am good I canceled the appointment",
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "shiftId": 1,
      "body": "I am good I canceled the appointment",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-20 10:06:40"
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "body": "Body text is required",
      }
    }
    ```

* Error response: Couldn't find a Comment with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Comment couldn't be found"
    }
    ```

### Delete a Comment

Delete an existing comment.

* Require Authentication: true
* Require proper authorization: Comment must belong to the current user
* Request
  <!--!!START SILENT -->
  * Method: DELETE
  * URL: /api/comments/:commentId
  <!--!!END -->
  <!--!!ADD -->
  <!-- * Method: ? -->
  <!-- * URL: ? -->
  <!--!!END_ADD -->
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "shiftId": 1,
      "body": "I am good I canceled the appointment",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-20 10:06:40"
    }
    ```

* Error response: Couldn't find a Comment with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Comment couldn't be found"
    }
    ```



### Get all  owned by the Current User

Returns all the products owned (created) by the current user.

* Require Authentication: true
* Request
  <!--!!START SILENT -->
  * Method: GET
  * URL: /api/spots/current
  <!--!!END -->
  <!--!!ADD -->
  <!-- * Method: ? -->
  <!-- * URL: ? -->
  <!--!!END_ADD -->
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

      ```json
    {
      "Posts": [
        {
          "id": 1,
          "sellerId": 1,
          "productName": "Vintage Y2K Blouse",
          "desc": "This vintage top is in near mint condition!",
          "categoryId": "women-top",
          "price": "20",
          "avgRating": 4.5,
          "previewImage": "image url"
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
        }
      ]
    }
    ```

