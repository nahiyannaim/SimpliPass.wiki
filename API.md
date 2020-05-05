## SimpliPass REST API
	
The SimpliPass RESTful API provides various responses based on HTTP requests to the server.

## Endpoints

**GET** `/course/comp 2150`

       A course object with all its info

```javascript

{
    "id": "COMP 2150",
    "department": "Computer Science",
    "difficulty": 7.2,
    "difficultyCount": 24,
    "name": "Object Orientation",
    "sectionRatings": {
        "George Clooney": {
            "count": 8,
            "rating": 3.7
        },
        "Leonardo DiCaprio": {
            "count": 12,
            "rating": 9.4
        }
    }
}

```

**GET** `/course`

      List of all courses


**GET** `/course/departments`

      List of all departments



**GET** `/course/departmentCourses/mathematics`

      List of all courses for this department

**GET** `/course/recommendations`

      List of all courses that have difficulty < 5




**PUT** `/course/math 1010/updateExistingCourse/...`

      Update review of existing course

**POST** `/course/new/math 1010/...`

      Add new review of new course


