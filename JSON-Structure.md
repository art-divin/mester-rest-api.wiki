# JSON Structure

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
### **DELETE** `project/$id`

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
      name = "Project 2";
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
