# `Pledge Palooza`

## Link to Live Site
https://pledgepalooza.onrender.com/

## Database Schema Design
<a href="https://dbdiagram.io/d/64deb5fb02bd1c4a5ef8d27e" target="_blank">Database Schema</a>

## API Documentation

## USER AUTHENTICATION/AUTHORIZATION

### Get all users

Returns the information about the all users in a dictionary.

* Require Authentication: false
* Request
  * Method: GET
  * URL: '/users/'
  * Body: none

* Successful Response when there is a logged in user
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "users": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith"
      }
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: '/auth/login'
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "email": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith"
      }
    }
    ```

* Error Response: All errors
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": validation_errors_to_error_messages(form.errors)
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: '/auth/signup'
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith"
      }
    }
    ```

* Error Response: All errors
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": validation_errors_to_error_messages(form.errors)
    }
    ```

## Projects

### Get all Projects

Returns all the projects.

* Require Authentication: false
* Request
  * Method: GET
  * URL: '/projects/'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "project": [
       {
            'id': 1,
            'name': "Magical Place",
            'description': "A magical place where you can play a game",
            "bannerImg": "S3bucketurl.com",
            "ownerId": 2,
            "ownerName" : "John",
            "category": 3,
            "endDate": "2023-09-20",
            "location": "New York"
        }
      ]
    }
    ```

* Error Response: All errors
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": validation_errors_to_error_messages(form.errors)
    }
    ```

### Get all Projects owned by the Current User

Returns all the projects owned (created) by the current user.

* Require Authentication: true
* Request
  * Method: GET
  * URL: '/projects/my-projects'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "my_projects": [
              {
            'id': 1,
            'name': "Magical Place",
            'description': "A magical place where you can play a game",
            "bannerImg": "S3bucketurl.com",
            "ownerId": 2,
            "ownerName" : "John",
            "category": 3,
            "endDate": "2023-09-20",
            "location": "New York"
        }
      ]
    }
    ```

* Error Response: All errors
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": validation_errors_to_error_messages(form.errors)
    }
    ```

### Get details of a Project from an id

Returns the details of a project specified by its id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: '/projects/:projectId'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
     "my_projects": [
              {
            'id': 1,
            'name': "Magical Place",
            'description': "A magical place where you can play a game",
            "bannerImg": "S3bucketurl.com",
            "ownerId": 2,
            "ownerName" : "John",
            "category": 3,
            "endDate": "2023-09-20",
            "location": "New York"
        }
      ]    ```

* Error Response: All errors
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": validation_errors_to_error_messages(form.errors)
    }
    ```

### Create a Project

Creates and returns a new project.

* Require Authentication: true
* Request
  * Method: POST
  * URL: '/projects'
  * Headers:
    * Content-Type: application/json
  * Body:

       ```json
     "my_projects": [
              {
            'id': 1,
            'name': "Magical Place",
            'description': "A magical place where you can play a game",
            "bannerImg": "S3bucketurl.com",
            "ownerId": 2,
            "ownerName" : "John",
            "category": 3,
            "endDate": "2023-09-20",
            "location": "New York"
        }
      ]    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
     "my_projects": [
              {
            'id': 1,
            'name': "Magical Place",
            'description': "A magical place where you can play a game",
            "bannerImg": "S3bucketurl.com",
            "ownerId": 2,
            "ownerName" : "John",
            "category": 3,
            "endDate": "2023-09-20",
            "location": "New York"
        }
      ]    ```



* Error Response: All errors
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": validation_errors_to_error_messages(form.errors)
    }
    ```

### Add an Image to a Project based on the Project's id

Create and return a new image for a project description specified by id.

* Require Authentication: true
* Require proper authorization: Spot must belong to the current user
* Request
  * Method: POST
  * URL: '/projects/:projectId/des-images'
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "url": "image url"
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
      "url": "image url"
    }
    ```

* Error Response: All errors
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": validation_errors_to_error_messages(form.errors)
    }
    ```

### Edit a Project

Updates and returns an existing project.

* Require Authentication: true
* Require proper authorization: project must belong to the current user
* Request
  * Method: PUT
  * URL: '/projects/:projectId'
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "address": "123 Disney Lane",
      "city": "San Francisco",
      "state": "California",
      "country": "United States of America",
      "lat": 37.7645358,
      "lng": -122.4730327,
      "name": "App Academy",
      "description": "Place where web developers are created",
      "price": 123
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,    ```json
     "my_projects": [
              {
            'id': 1,
            'name': "Magical Place",
            'description': "A magical place where you can play a game",
            "bannerImg": "S3bucketurl.com",
            "ownerId": 2,
            "ownerName" : "John",
            "category": 3,
            "endDate": "2023-09-20",
            "location": "New York"
        }
      ]    ```



* Error Response: All errors
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": validation_errors_to_error_messages(form.errors)
    }
    ```

### Delete a Project

Deletes an existing project.

* Require Authentication: true
* Require proper authorization: Project must belong to the current user
* Request
  * Method: DELETE
  * URL: '/projects/:projectId'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted"
    }
    ```

* Error Response: All errors
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": validation_errors_to_error_messages(form.errors)
    }
    ```

### Get all Rewards by Project id

Returns all the rewards written for the project.

* Require Authentication: true
* Request
  * Method: GET
  * URL: '/projects/projectId/rewards'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "rewards": [
        {
          "id": 1,
          "projectId": 1,
          "name": "Signed Copy of Groovy Board Game",
          "description": "This is an awesome game!",
          "price": 50,
          "est_delivery": "2023-09-23",
          "quantity": 200
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36" ,
        }
      ]
    }
    ```

* Error Response: All errors
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": validation_errors_to_error_messages(form.errors)
    }
    ```


### Create a Reward for a Project based on the Project's id

Create and return a new reward for a project specified by id.

* Require Authentication: true
* Request
  * Method: POST
  * URL: '/projects/:projectId/rewards'
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "review": "This was an awesome spot!",
      "stars": 5,
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "rewards": [
        {
          "id": 1,
          "projectId": 1,
          "name": "Signed Copy of Groovy Board Game",
          "description": "This is an awesome game!",
          "price": 50,
          "est_delivery": "2023-09-23",
          "quantity": 200
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36" ,
        }
      ]
    }
    ```


* Error Response: All errors
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": validation_errors_to_error_messages(form.errors)
    }
    ```



### Add an Image to a Reward based on the Reward's id

Create and return a new image for a review specified by id.

* Require Authentication: true
* Require proper authorization: Review must belong to the current user
* Request
  * Method: POST
  * URL: '/rewards/:rewardId/image'
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "url": "image url"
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
      "imageable_id": 2,
      "imageable_type": "reward"
      "url": "image url"
    }
    ```

* Error Response: All errors
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": validation_errors_to_error_messages(form.errors)
    }
    ```



### Edit a Reward

Update and return an existing reward.

* Require Authentication: true
* Require proper authorization: Reward must belong to the current user
* Request
  * Method: PUT
  * URL: '/projects/:projectId/rewards/:reviewId'
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "review": "This was an awesome spot!",
      "stars": 5,
    }
    ```
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "rewards": [
        {
          "id": 1,
          "projectId": 1,
          "name": "Signed Copy of Groovy Board Game",
          "description": "This is an awesome game!",
          "price": 50,
          "est_delivery": "2023-09-23",
          "quantity": 200
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36" ,
        }
      ]
    }
    ```

* Error Response: All errors
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": validation_errors_to_error_messages(form.errors)
    }
    ```




### Delete a Reward

Delete an existing reward.

* Require Authentication: true
* Require proper authorization: Reward must belong to the current user
* Request
  * Method: DELETE
  * URL: '/projects/:projectId/rewards/:rewardId'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted"
    }
    ```

* Error Response: All errors
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": validation_errors_to_error_messages(form.errors)
    }
    ```



### Get all of the Backed Projects by userId

Return all the backed projects that the current user has backed.

* Require Authentication: true
* Request
  * Method: GET
  * URL: '/users/current/backed-projects'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Backed_projects": [
        {
          "id": 1,
          "projectId": 2,
          "rewardId": 3,
          "userId": 4,
          "cost": 15,
          "created_at": "2021-11-19 20:39:36",
          "updated_at": "2021-11-19 20:39:36" ,
        }
      ]
    }
    ```
* Error Response: All errors
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": validation_errors_to_error_messages(form.errors)
    }
    ```


### Back (POST) backed status by projectId

Create and return a new backed_project status for a project specified by id.

* Require Authentication: true
* Require proper authorization: Project must NOT belong to the current user
* Request
  * Method: POST
  * URL: '/projects/:projectId/back'
  * Body:

    ```json
    {
      "cost": 200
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
          "projectId": 2,
          "rewardId": 3,
          "userId": 4,
          "cost": 200,
          "created_at": "2021-11-19 20:39:36",
          "updated_at": "2021-11-19 20:39:36" ,
    }
    ```

* Error Response: All errors
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": validation_errors_to_error_messages(form.errors)
    }
    ```

## IMAGES

### Get all images
* Request
  * Method: GET
  * URL: '/images/'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "images": [
                ...........
                ]
    }
    ```

* Error Response: All errors
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": validation_errors_to_error_messages(form.errors)
    }
    ```

