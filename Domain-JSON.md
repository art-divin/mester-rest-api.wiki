# JSON Structure

- [Project Entity](#project-entity)
	- [**GET** `/projects`](#get-projects)
	- [**GET** `/project/$id`](#get-projectid)
	- [**DELETE** `/project/$id`](#delete-projectid)
	- [**POST** `/project`](#post-project)
- [TestCase Entity](#testcase-entity)
	- [**GET** `/project/$id/testcases`](#get-projectidtestcases)
	- [**GET** `/testcase/$id`](#get-testcaseid)
	- [**DELETE** `/testcase/$id`](#delete-testcaseid)
	- [**POST** `/testcase`](#post-testcase)
- [TestStep Entity](#teststep-entity)
	- [**GET** `/testcase/$id/steps`](#get-testcaseidsteps)
	- [**POST** `/step`](#post-step)
	- [**DELETE** `/step/$id`](#delete-stepid)
- [CaseTest Entity](#casetest-entity)
	- [**GET** `/project/$id/tests`](#get-projectidtests)
	- [**POST** `/test/$id/submit`](#post-testidsubmit)
	- [**POST** `/project/$id/test`](#post-projectidtest)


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

This request responds with a specific Project body. Specify ID parameter in order to fetch specific Project instance.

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

This request deletes specified Project. Specify ID parameter in order to delete specific Project instance.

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
      "status": "ok"
    }

## TestCase Entity
### **GET** `/project/$id/testcases`

This request responds with all available TestCase instances for specified project. Specify ID parameter in order to fetch specific Project TestCase instances.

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

This request responds with specific TestCase instance. Specify ID parameter in order to fetch specific TestCase.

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

This request deletes specified TestCase. Specify ID parameter in order to remove specific TestCase.

#### Response Example:
    {
      "status": "ok"
    }
-
### **POST** `/testcase`

This request creates a TestCase instance.

#### Request Example:
    {
      "projectId": 2,
      "title": "Test Case Door"
    }

#### Response Example:
    {
      "status": "ok"
    }

## TestStep Entity
### **GET** `/testcase/$id/steps`

This method returns TestStep entities for specified TestCase entity. Specify ID parameter in order to get specific TestCase TestStep instances.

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

This method creates a TestStep as specified in the request payload.

#### Request Example:
    {
        "number": 3,
        "testCaseId": "4",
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

## CaseTest Entity
### **GET** `/project/$id/tests`

This method returns all instances of CaseTest that are available. Specify ID parameter in order to fetch CaseTest instances for specific Project.

#### Response Example:
    {
      "status": "ok",
      "result": 
      [
        {
          "id": "2",
          "status": "default",
          "creationDate": "2015-04-07 19:54:55 +0000",
          "startDate": null,
          "endDate": null,
          "projectId": "2",
          "caseTests": 
          [
            {
              "id": "3",
              "status": "default",
              "creationDate": "2015-04-07 19:54:55 +0000",
              "stepTests": 
              [
                {
                  "id": "5",
                  "status": "default",
                  "creationDate": "2015-04-07 19:54:55 +0000",
                  "testStepId": "6",
                  "caseTestId": "3"
                },
                {
                  "id": "6",
                  "status": "default",
                  "creationDate": "2015-04-07 19:54:55 +0000",
                  "testStepId": "5",
                  "caseTestId": "3"
                }
              ],
              "testId": "2",
              "testCaseId": "3"
            }
          ]
        }
      ]
    }
-
### **POST** `/test/$id/submit`

This request updates instance of CaseTest. Specify ID parameter in order to update specific CaseTest.

#### Request Example:
    {
      "caseTests" : [
        {
          "id" : "1",
          "stepTests" : [
            {
              "id" : "1",
              "status" : "default",
            },
            {
              "id" : "2",
              "status" : "default",
            }
          ]
        },
        {
          "id" : "2",
          "stepTests" : [
            {
              "id" : "3",
              "status" : "default",
            },
            {
              "id" : "4",
              "status" : "default",
            }
          ]
        }
      ]
    }

#### Response Example:
    {
      "status": "ok",
      "result": {
        "id": "1",
        "status": "default",
        "creationDate": "2015-04-25 14:01:40 +0200",
        "startDate": "2015-04-25 14:03:36 +0200",
        "endDate": null,
        "projectId": "1",
        "caseTests": 
        [
          {
            "id": "1",
            "status": "default",
            "creationDate": "2015-04-25 14:01:40 +0200",
            "stepTests": 
            [
              {
                "id": "1",
                "status": "default",
                "creationDate": "2015-04-25 14:01:40 +0200",
                "testStepId": "3",
                "caseTestId": "1"
              },
              {
                "id": "2",
                "status": "default",
                "creationDate": "2015-04-25 14:01:40 +0200",
                "testStepId": "4",
                "caseTestId": "1"
              }
            ],
            "testId": "1",
            "testCaseId": "2"
          },
          {
            "id": "2",
            "status": "default",
            "creationDate": "2015-04-25 14:01:40 +0200",
            "stepTests": 
            [
              {
                "id": "3",
                "status": "default",
                "creationDate": "2015-04-25 14:01:40 +0200",
                "testStepId": "2",
                "caseTestId": "2"
              },
              {
                "id": "4",
                "status": "default",
                "creationDate": "2015-04-25 14:01:40 +0200",
                "testStepId": "1",
                "caseTestId": "2"
              }
            ],
            "testId": "1",
            "testCaseId": "1"
          }
        ]
      }
    }
-
### **POST** `/project/$id/test`

This request creates a new instance of CaseTest. Specify ID parameter in order to create CaseTest instance for specific project.

#### Response Example:
    {
      "status": "ok",
      "result": {
        "id": "13",
        "status": "default",
        "creationDate": "2015-04-26 13:59:59 +0000",
        "startDate": null,
        "endDate": null,
        "projectId": "2",
        "caseTests": 
        [
          {
            "id": "30",
            "status": "default",
            "creationDate": "2015-04-26 13:59:59 +0000",
            "stepTests": null,
            "testId": "13",
            "testCaseId": "7"
          },
          {
            "id": "31",
            "status": "default",
            "creationDate": "2015-04-26 13:59:59 +0000",
            "stepTests": null,
            "testId": "13",
            "testCaseId": "3"
          },
          {
            "id": "32",
            "status": "default",
            "creationDate": "2015-04-26 13:59:59 +0000",
            "stepTests": null,
            "testId": "13",
            "testCaseId": "4"
          },
          {
            "id": "33",
            "status": "default",
            "creationDate": "2015-04-26 13:59:59 +0000",
            "stepTests": null,
            "testId": "13",
            "testCaseId": "20"
          }
        ]
      }
    }