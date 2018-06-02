
POST /api/course -
createCourse
creates a course

DELETE /api/course/{id} -
deleteCourse
deletes a course by id

GET /api/course -
findAllCourses
retrieves all the courses

GET /api/course/{id} -
findCourseById
retrieves a course by id


PUT /api/course -
updateCourse
updates a course by id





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
