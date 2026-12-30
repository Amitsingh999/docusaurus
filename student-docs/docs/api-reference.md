---
title: API Reference
sidebar_position: 4
---

Sample REST APIs of the Student Management System.

| Method | Endpoint          | Purpose             |
|--------|-------------------|---------------------|
| GET    | `/students`       | List all students   |
| POST   | `/students`       | Add a new student   |
| PUT    | `/students/:id`   | Update a student    |
| DELETE | `/students/:id`   | Delete a student    |

## Sample response

`GET /students`

~~~json
[
  { "id": 1, "name": "Rahul Kumar", "class": "10", "rollNo": 12 }
]
~~~