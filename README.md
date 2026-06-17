# API Testing & Validation Framework

## 📌 Project Overview

This project demonstrates API testing and validation using Postman, REST APIs, JavaScript assertions, and SQL validation queries.

The framework validates CRUD (Create, Read, Update, Delete) operations and automates response verification through test scripts. It is designed to simulate real-world Software Development Engineer in Test (SDET) workflows involving API testing, response validation, performance checks, and backend verification.

---

## 🚀 Technologies Used

* Postman
* REST APIs
* JavaScript (Postman Scripts)
* SQL
* GitHub

---

## 🎯 Features

### GET API Testing

* Fetch records from API
* Validate status code
* Validate response time
* Validate response headers
* Validate JSON structure

### POST API Testing

* Create new resources
* Verify response payload
* Validate generated resource ID

### PUT API Testing

* Update existing resources
* Verify updated data
* Validate response correctness

### DELETE API Testing

* Delete resources
* Validate successful deletion response

---

## ✅ Automated Assertions

The framework performs automated validation for:

* HTTP Status Codes
* Response Time Validation
* Response Header Validation
* JSON Payload Validation
* API Response Structure Validation
* CRUD Operation Verification

---

## 📂 Project Structure

API-Testing-Framework

├── README.md

├── screenshots

│ ├── get-api.png

│ ├── post-api.png

│ ├── put-api.png

│ └── delete-api.png

├── postman_collection

│ └── API_Testing_Framework.postman_collection.json

├── test_cases

│ └── TestCases.xlsx

└── sql_queries

└── validation_queries.sql

---

## 🔗 API Endpoints Tested

| Method | Endpoint |
| ------ | -------- |
| GET    | /posts   |
| POST   | /posts   |
| PUT    | /posts/1 |
| DELETE | /posts/1 |

Base URL:

https://jsonplaceholder.typicode.com

---

## 🧪 Test Scenarios Covered

### GET Request Validation

* Verify status code is 200
* Verify response time is under threshold
* Verify Content-Type is JSON
* Verify response contains required fields

### POST Request Validation

* Verify status code is 201
* Verify request payload is stored correctly
* Verify resource ID is generated

### PUT Request Validation

* Verify status code is 200
* Verify updated data is returned
* Verify existing data integrity

### DELETE Request Validation

* Verify successful deletion response
* Verify no server-side errors occur

---

## 📊 SQL Validation Queries

Sample database validation queries included:

```sql
SELECT * FROM posts;

SELECT COUNT(*) FROM posts;

SELECT * FROM posts WHERE id = 1;

SELECT * FROM users;
```

## 📸 Screenshots

Project execution screenshots are available in the screenshots folder demonstrating successful execution of:

* GET API Testing
* POST API Testing
* PUT API Testing
* DELETE API Testing

---

## 💡 Learning Outcomes

Through this project, I gained hands-on experience in:

* API Testing
* Postman Collections
* Automated Assertions
* REST API Validation
* JSON Data Handling
* CRUD Testing
* SQL Validation
* Test Case Design
* Software Testing Fundamentals

---

## 👨‍💻 Author

**Pravin Kumar**
