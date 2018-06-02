## CourseService.java

**createCourse**
`creates a course`
`POST /api/course `

**deleteCourse**
`deletes a course by id`
`DELETE /api/course/{id}`

**findAllCourses**
`retrieves all the courses`
`GET /api/course`

**findCourseById**
`retrieves a course by id`
`GET /api/course/{id}`


**updateCourse**
`updates a course by id`
`PUT /api/course`





## LessonService.java


**createLesson**
`creates a lesson for a module `
`POST /api/course/{cid}/module/{mid}/lesson`


**deleteLesson**
``deletes a lesson by id``
``DELETE /api/lesson/{id}``


**findAllLessons**
`retrieves all the lessons`
`GET /api/lesson`


**findLessonById**
`retrieves a lesson by id`
`GET /api/lesson/{id}`


**findAllLessonssForModule**
`retrieves all lessons for module`
`GET /api/course/{cid}/module/{mid}/lesson`


**updateLesson**
`updates a lesson by id`
`PUT /api/lesson/{id}`
