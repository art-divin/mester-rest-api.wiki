# JSON Structure

- [Project Entity](#project-entity)
	- [**GET** `/projects`](#get-projects)
	- [**GET** `/project/$id`](#get-projectid)
	- [**DELETE** `/project/$id`](#delete-projectid)
	- [**POST** `/project`](#post-project)
- [Test Case Entity](#test-case-entity)
	- [**GET** `/project/$id/testcases`](#get-projectidtestcases)
	- [**GET** `/testcase/$id`](#get-testcaseid)
	- [**DELETE** `/testcase/$id`](#delete-testcaseid)
	- [**POST** `/testcase`](#post-testcase)


## Project Entity
### **GET** `/projects`

This request responds with a list of all Project instances that are available.

#### Response Example:
    {
      "result": 
     [
        {
          "id": "1",
          "name": "Project 1",
          "creationDate": "2015-03-25 19:38:30 +0000"
        }
      ],
      "status": "ok"
    }
-
### **GET** `/project/$id`

This request responds with a specific project body. Specify ID parameter in order to fetch specific project.

#### Response Example:
    {
      "result": {
        "id": "1",
        "name": "Project 1",
        "creationDate": "2015-03-25 19:38:30 +0000"
      },
      "status": "ok"
    }
-
### **DELETE** `/project/$id`

This request deletes specified project. Specify ID parameter in order to delete specific project.

#### Response Example:
    {
      "status": "ok"
    }
-
### **POST** `/project`

This request creates a Project entity and responds with all available Project instances.

#### Request Example:
    {
      "name": "Project 2"
    }

#### Response Example:
    {
      "result": 
      [
        {
          "id": "2",
          "name": "Project 1",
          "creationDate": "2015-04-07 19:54:55 +0000"
        },
        {
          "id": "4",
          "name": "Project 2",
          "creationDate": "2015-04-07 20:11:56 +0000"
        }
      ],
      "status": "ok"
    }

## Test Case Entity
### **GET** `/project/$id/testcases`

This request responds with all available Test Case instances for specified project. Specify ID parameter in order to fetch specific project Test Cases.

#### Response Example:
    {
      "result": 
      [
        {
          "id": "4",
          "title": "Test Case 2",
          "creationDate": "2015-04-07 19:54:55 +0000",
          "projectId": "2",
          "steps": 
          [
            {
              "id": "7",
              "number": 1,
              "text": "text for the first step",
              "creationDate": "2015-04-07 19:54:55 +0000",
              "testCaseId": "4"
            }
          ]
      ],
      "status": "ok"
    }
-
### **GET** `/testcase/$id`

This request responds with specific Test Case instance. Specify ID parameter in order to fetch specific Test Case.

#### Response Example:
    {
      "result": {
        "id": "4",
        "title": "Test Case 2",
        "creationDate": "2015-04-07 19:54:55 +0000",
        "projectId": "2",
        "steps": 
        [
          {
            "id": "7",
            "number": 1,
            "text": "text for the first step",
            "creationDate": "2015-04-07 19:54:55 +0000",
            "testCaseId": "4"
          }
        ]
      },
      "status": "ok"
    }
-
### **DELETE** `/testcase/$id`

This request deletes specified Test Case. Specify ID parameter in order to remove specific Test Case.

#### Response Example:
    {
      "status": "ok"
    }
-
### **POST** `/testcase`

This request creates a Test Case instance.

#### Request Example:
    {
      "projectId": 2,
      "title": "Test Case Door"
    }

#### Response Example:
    {
      "status": "ok"
    }

## Step Entity
### **GET** `/testcase/$id/steps`

This method returns test steps for specified TestCase entity. Specify ID parameter in order to get specific Test Case' `Step`s.

#### Response Example:
    {
      "result": 
      [
        {
          "id": "5",
          "number": 1,
          "text": "text for the first step",
          "creationDate": "2015-04-07 19:54:55 +0000",
          "testCaseId": "3"
        },
        {
          "id": "6",
          "number": 2,
          "text": "text for the second step",
          "creationDate": "2015-04-07 19:54:55 +0000",
          "testCaseId": "3"
        }
      ],
      "status": "ok"
    }
-
### **POST** `/step`

This method creates a step as specified in the request payload.

#### Request Example:
    {
        "number": 3,
        "testCaseId": 4,
        "text": "third step"
    }

#### Response Example:
    {
      "status": "ok"
    }
-
### **DELETE** `/step/$id`

This method removes TestStep entity. Specify ID parameter in order to remove specific TestStep instance.

#### Response Example:
    {
      "status": "ok"
    }
