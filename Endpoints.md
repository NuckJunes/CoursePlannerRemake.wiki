# Endpoints

## POST /Login
* Logs the user into the system
* Body: UserRequestDTO
* Response: UserResponseDTO

## POST /Course
* Add a new course into the system
* Body: CourseRequestDTO
* Response: CourseResponseDTO

## Patch /Course/{CourseId}
* Edits a existing course
* Body: CourseRequestDTO
* Response: CourseResponseDTO

## DELETE /Course/{CourseId}
* Body:
* Response: CourseResponseDTO

