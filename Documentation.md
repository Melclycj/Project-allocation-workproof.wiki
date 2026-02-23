# Databnase Design
## ER diagram
<img width="1109" height="1028" alt="image" src="https://github.com/user-attachments/assets/a35416b9-f42f-483d-b247-1c290c7a6885" />


## Relational Schema
<img width="1100" height="651" alt="image" src="https://github.com/user-attachments/assets/443ed5f5-bf37-446a-8e82-9dd0c8eccfbe" />

# Testing Report
[Unit test on Database function.pdf](https://github.com/user-attachments/files/25474552/db_unit.1.pdf)

[Unit test on backend API (4).pdf](https://github.com/user-attachments/files/25474555/unit_API.4.pdf)

[Integration test on API + database.pdf](https://github.com/user-attachments/files/25474550/Integration_test.1.pdf)

[User test .pdf](https://github.com/user-attachments/files/25474549/User_testing_result.1.pdf)

# API Documentation

This document describes all endpoints for the `/students`, `/skills`, `/admin`, and `/clients` routers.  
All endpoints requiring authentication expect a valid user session (e.g., via bearer token).

---
## Common Error message

Status Code 500
```json
{ "detail": "Database error" }
```
---
## `/login ` 
### Register User `POST /register `

```json
{
    "email": "senseisGOD@email.com",
    "password": "...", /* hash of the password*/
}
```
---

## `/students` (Student API)

### `GET /students/identity`
**Description:** Get the authenticated student's identity.

**Response:**
```json
{
  "studentid": 123,
  "firstname": "John",
  "surname": "Doe",
  "secondaryemail": "john.doe@uni.edu",
  "email": "john@uni.edu"
}
```

---

### `POST /students/identity/edit`
**Description:** Edit the authenticated student's identity.

**Request Body:**
```json
{
  "familyName": "Doe",
  "givenName": "John",
  "secondary_email": "john.doe@uni.edu",
  "sid": "z1234567"
}
```
**Response:**
```json
{ "message": "Student identity updated successfully" }
```

---

### `GET /students/skills`
**Description:** Get the student's skills, WAM, description, and available skills.

**Response:**

Status Code 200
```json
{
  "selfdescription": "I am a CS student.",
  "wam": 85.5,
  "studentSkills": [
    { "name": "Python", "level": 3 }
  ],
  "availableSkills": [
    { "skill_id": 1, "name": "Python", "description": "Programming language" }
  ]
}
```
Status Code 404
```json
{
  "detail": "No skills found"
}
```
---

### `POST /students/skills/edit`
**Description:** Edit the authenticated student's identity.

**Request Body:**
```json
{
  "self_description": "Doe",
  "wam": "John",
  "skills": []
}
```
**Response:**

Status code 200
```json
{ "message": "Student identity updated successfully" }
```
Status code 500
```json
{ "detail": "Failed to update skills"}
```

---

### `GET /students/all`
**Description:** Get all student dashboard info (identity, skills, group preferences).

**Response:**

Status Code 200
```json
{
  "identity": { ... },   // Same as /students/identity
  "skills": { ... },     // Same as /students/skills
  "groupPreferences": []
}
```

---

### `GET /students/groups`
**Description:** Get all groups the student belongs to.

**Response:**

Status code 200
```json
[
  {
    "groupid": 1,
    "groupname": "Team Alpha",
    "groupowner": 123,
    "joincode": "ABCDEF",
    "preference1": 1,
    "preference2": 2,
    "preference3": 3,
    "preference4": 4,
    "preference5": 5,
    "teammate": [
      { "student_id": 123 },
      { "student_id": 456 }
    ]
  }
]
```
Status code 404
```json
{
  "detail":"No groups found for this student"
}
```

---

### `POST /students/group/add`
**Description:** Create a new group and add the student(group owner) to it.

**Request Body:**
```json
{
  "groupName": "Team Alpha",
  "joinCode": "ABCDEF",
  "preference1": 1,
  "preference2": 2,
  "preference3": 3,
  "preference4": 4,
  "preference5": 5
}
```
**Response:**

Status Code 200
```json
{ "group_id": 1 }
```
Status Code 409
```json
{ "detail":"Group name or join code already exists"}
```

---

### `POST /students/group/edit`
**Description:** Edit a group (by the owner).

**Request Body:** *(same as add)*
```json
{
  "groupName": "Team Alpha",
  "joinCode": "ABCDEF",
  "preference1": 1,
  "preference2": 2,
  "preference3": 3,
  "preference4": 4,
  "preference5": 5
}
```
**Response:**

Status Code 200
```json
{ "group_id": 1 }
```
Status Code 409
```json
{ "detail":"Group name or join code already exists"}

---

### `POST /students/group/join`
**Description:** Join a group by join code.

**Query Parameter:** `joinCode=ABCDEF`

**Response:**

Status Code 200
```json
{ "group_id": 1 }
```
Status Code 409
```json
{ "detail": "Student already in a grou" }
```
---

### `GET /students/group/join`

**Description:**  
Retrieve group(s) by join code. Requires authentication.

**Query Parameters:**
- `join_code` (string, required): The join code of the group.

**Request Example:**
```
GET /students/group/join?join_code=ABCDEF
Authorization: Bearer <token>
```

**Response Example:**
```json
[
  {
    "groupID": 1,
    "groupName": "Team Alpha",
    "groupOwner": 123,
    "joinCode": "ABCDEF",
    "preference1": 1,
    "preference2": 2,
    "preference3": 3,
    "preference4": 4,
    "preference5": 5
  }
]
```

**Error Response Example:**
```json
{
  "detail": "No group found with this code"
}
```

---

## `/skills` (Skills API)

### `GET /skills/available`
**Description:** Get all available skills.

**Response:**
```json
[
  { "skill_id": 1, "name": "Python", "description": "Programming language" }
]
```

---

## `/admin` (Admin API)

### `GET /admin/allocations`
**Description:** Get all group allocations and system skills.

**Response:**
```json
{
  "allocations": [
    {
      "groupID": 1,
      "groupName": "Team Alpha",
      "projectId": 10,
      "rationale": "Best fit"
    }
  ],
  "systemSkills": [
    { "skill_id": 1, "name": "Python", "description": "Programming language" }
  ]
}
```

---

### `POST /skills/add_skill`
**Description:** Add a new skill.

**Request Body:**
```json
{
  "name": "Python",
  "description": "Programming language"
}
```
**Response:**

Status code 200
```json
{ "skill_id": 1, "name": "Python", "description": "Programming language" }
```
Status Code 409
```json
{ "detail": "Skill already exists"}
```
---

### `PUT /skills/update_skill/{skill_id}`
**Description:** Edit an existing skill.

**Request Body:**
```json
{
  "name": "Python 3",
  "description": "Modern Python"
}
```
**Response:**
```json
{ "skill_id": 1 }
```

---

### `DELETE /skills/delete_skill/{skill_id}`
**Description:** Delete a skill.

**Response:**
```json
{ "skill_id": 1 }
```

---

## `/clients` (Client API)

### `GET /clients/all`
**Description:** Get client identity and all their projects.

**Response:**
```json
{
  "clientIdentity": {
    "client_id": 1,
    "firstName": "Alice",
    "surName": "Smith",
    "organisationName": "Acme Corp",
    "companyDescription": "A company",
    "email": "alice@acme.com"
  },
  "projects": [
    {
      "project_id": 1,
      "title": "Project X",
      "fullDescription": "Details...",
      "expectedOutcome": "Outcome",
      "academicResult": 80,
      "minGroupSize": 3,
      "maxGroupSize": 5,
      "requiredSkills": [
        { "skill_id": 1, "name": "Python", "level": 3 }
      ],
      "recommendedSkills": [
        { "skill_id": 2, "name": "SQL", "level": 2 }
      ]
    }
  ]
}
```

---

### `GET /clients/identity`
**Description:** Get client identity.

**Response:** *(same as above, `clientIdentity` field)*

---

### `POST /clients/identity/edit`
**Description:** Edit client identity.

**Request Body:**
```json
{
  "firstName": "Alice",
  "surName": "Smith",
  "organisationName": "Acme Corp",
  "companyDescription": "A company"
}
```
**Response:**
```json
{ "client_id": 1 }
```

---

### `GET /clients/projects`
**Description:** Get all projects for the client.

**Response:**
```json
{
  "projects": [
    {
      "project_id": 1,
      "title": "Project X",
      "fullDescription": "Details...",
      "expectedOutcome": "Outcome",
      "academicResult": 80,
      "minGroupSize": 3,
      "maxGroupSize": 5,
      "numGroups": 4,
      "wamWeight": 0.3,
      "skillWeight": 0.7,
      "requiredSkills": [
        { "skill_id": 1, "name": "Python", "level": 3 }
      ],
      "recommendedSkills": [
        { "skill_id": 2, "name": "SQL", "level": 2 }
      ]
    }
  ]
}
```

---

### `POST /clients/projects/add`
**Description:** Add a new project.

**Request Body:**
```json
{
  "title": "Project X",
  "fullDescription": "Details...",
  "expectedOutcome": "Outcome",
  "academicResult": 80,
  "minGroupSize": 3,
  "maxGroupSize": 5,
  "numGroups": 4,
  "wamWeight": 0.3,
  "skillWeight": 0.7,
  "requiredSkills": [
    { "skillId": 1, "name": "Python", "level": 3 }
  ],
  "desiredSkills": [
    { "skillId": 2, "name": "SQL", "level": 2 }
  ]
}
```
**Response:** 

Status Code 200
*(project object as above)*
Status Code 409
```json
{ "detail":"Project already exists" }
```

---

### `POST /clients/project/edit`
**Description:** Edit an existing project.

**Request Body:** *(same as add, but must include `projectId` field)*

**Response:**
```json
{ "project_id": 1 }
```

---

### `POST /clients/projects/delete`
**Description:** Delete a project.

**Request Body:**
```json
{ "projectId": 1 }
```
**Response:**
```json
{ "project_id": 1 }
```

---

### Get All Group 
```json
{
    "group_id": 001,
    "size": 5,
    "preference":[
        001, 002, 003, 004, 005 /* fixed list of group id, index 0 = 1st preference"*/
    ] ,
    "members":[
        {
            "student_id": 1,
            "self_description": "I'm a year 3 student studying..." ,
            "academic_result": 80,
            "skill": [
                {"skill_id": 1,  /* i can send the skills together*/
                "skill_level": 5},  /* or i can provide API for you to search for skills yourself*/
                {"skill_id": 003,
                "skill_level": 2}   
            ]
        },
        {
            "student_id": 2,
            "self_description": "I'm a year 3 student studying..." ,
            "academic_result": 80,
            "skill": [
                {"skill_id": 1, 
                "skill_level": 0},  
                {"skill_id": 003,
                "skill_level": 2}   
            ]
        },
        //.. the rest members in same json format
    ]
}
```
### Get all Project
```json
{
    "Project_id": 001,
    "complaince_note": "we want devoted students", //not implemented for now, empty
    "min_group_size": 6,
    "max_group_size": 4,
    "min_academic": 75,
    "num_groups": 4,
    "wam_weight": 0.3,
    "skill_weight": 0.7,
    "required_skill": [
        {"skill_id": 001,  
        "skill_level": 2},  
        {"skill_id": 003,
        "skill_level": 2}   
    ],
    "recommanded_skill": [
        {"skill_id": 002, 
        "skill_level": 3},  
    ]
}
```

### Get all information for allocation /allocations/all
```json
{
    "groups": {
        //see groups 
    },
    "projects":{
        //see projects
    }
}
```

---

## Notes

- All endpoints may return error responses with a JSON body:  
  ```json
  { "detail": "Error message" }
  ```
- All endpoints requiring authentication expect a valid session (e.g., via bearer token).
- Field names and types are as shown; some endpoints may return additional fields depending on database content.

---
