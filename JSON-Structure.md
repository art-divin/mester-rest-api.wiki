# JSON Structure

## Project Entity
### **GET** `/projects`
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
#### Response Example:
    {
      "status": "ok"
    }
-
### **POST** `/project`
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
