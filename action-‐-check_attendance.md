### File path

`src/actions/check_attendance.php`

### Description

This file performs marking user's presence/absence for the lectures student is enrolled in.

### Business logic

- Access check
- Input checks
- Checking if current user is the actual lecturer
- Checking if student is enrolled in the course
- Creating/deleting attendance record

### Tests

`tests/check_attendance.test.php`

1. `testAccessDeniedForNonLecturer` tests denial of database updates in case current user is not the lecturer for the course.
2. `testPayloadMissing` tests if all required fields are submitted.
3. `testNotActualLecturer` tests if current user is an actual lecturer for the lecture.