# Endpoints

## POST /Login
* Logs the user into the system
* Body: LoginRequestDTO
* Response: AccountReturnDTO

## POST /Course
* Add a new course into the system
* Body: Course
* Response: Course

## PATCH /Course/{CourseId}
* Edits a existing course
* Body: Course
* Response: Course

## DELETE /Course/{CourseId}
* Deletes a course from the system
* Body:
* Response: Course

## POST /Account
* Creates a new account
* Body: AccountCreateDTO
* Response: AccountReturnDTO

## GET /Schedule/{scheduleId}
* Gets a schedule
* Body: 
* Response: ScheduleResponseDTO

## POST /Schedule/{UserId}
* Creates a new schedule for the associated user
* Body: ScheduleRequestDTO
* Response: ScheduleResponseDTO

## PATCH /Schedule/{ScheduleId}
* Edits an existing schedule
* Body: ScheduleRequestDTO
* Response: ScheduleResponseDTO

## DELETE /Schedule/{ScheduleId}
* Deletes a Schedule
* Body: 
* Response: ScheduleResponseDTO

## GET /Course
* Gets all courses
* Body:
* Response: Course
