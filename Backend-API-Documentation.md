# `Pledge Palooza`

## Link to Live Site
https://pledgepalooza.onrender.com/

## Database Schema Design
<a href="https://dbdiagram.io/d/64deb5fb02bd1c4a5ef8d27e" target="_blank">Database Schema</a>

## API Documentation

## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Authentication required"
    }
    ```