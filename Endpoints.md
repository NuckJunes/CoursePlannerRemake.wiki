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
* Deletes a course from the system
* Body:
* Response: CourseResponseDTO

## Post /Account
* Creates a new account
*
*

## Post /Schedule/{UserId}
* Creates a new schedule for the associated user
*
*

## Patch /Schedule/{ScheduleId}
* Edits an existing schedule
*
*
