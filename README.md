# API Testing with Postman

## About This Repository

This repository documents my practical learning journey in API testing using Postman.

I created it to gain hands-on experience with REST APIs, understand how different HTTP methods work, and learn how to validate API requests and responses.

For my first practical exercise, I used the [Restful Booker API](https://restful-booker.herokuapp.com/) to practise creating and updating resources.

## Tools and Technologies

- **Postman:** API development and testing.
- **Restful Booker API:** Sample REST API used for practical exercises.
- **JSON:** Data format used for sending request bodies and receiving responses.
- **Git and GitHub:** Version control and documentation.

## What I Have Practised

### 1. POST Request

I used the POST method to create a new booking.

**What I learned:**
- How to configure a POST request in Postman.
- How to send data in JSON format.
- How to inspect the server response.
- How to retrieve the generated booking ID.

### 2. GET Request
I used the GET method to retrieve the new booking I created

**What I learned:**
- How to retrieve a record using a generated booking ID
- How to inspect the response to see if it is the same as the one created

### 3. PUT Request

After creating a booking, I used its generated booking ID to identify the resource I wanted to update.

**What I learned:**
- How to use a resource ID in an API endpoint.
- How to configure a PUT request.
- How to modify existing resource data.
- The importance of authentication when performing certain API operations.

### 4. PATCH Request

After creating a booking, I used its generated booking ID to identify the resource I wanted to partially update.

**What I learned:**
- How to use a resource ID in an API endpoint to partially modify a record.
- How to configure a Patch request
- How to partially modify existing resource data

### 3. Authentication

During the PUT request exercise, I encountered a `403 Forbidden` response.

This introduced me to API authentication and the need to understand the authentication requirements of an endpoint before performing certain operations.

## Repository Structure

```text
api-testing-with-postman/
│
├── README.md
│
├── POST-and-PUT/
│   ├── post-request/
│   │   └── post-booking.json
│   │
│   ├── put-request/
│   │   └── put-booking.json
│   │
│   └── screenshots/
│       ├── post-response.png
│       └── put-response.png
│
└── learning-notes.md
```

## Learning Objectives

As I continue working on this repository, I intend to practise:

- PATCH and DELETE requests.
- HTTP status codes and response validation.
- Request headers and authentication.
- Query parameters.
- Environment variables.
- API chaining.
- Writing automated API tests.

## Learning Approach

This repository is part of my ongoing effort to understand software testing through practical exercises rather than theory alone.

I will continue adding request examples, test scenarios, screenshots, and notes as I learn.

**This is a work in progress.**
