### File path

`src/actions/delete_course.php`

### Description

This file performs deletion (cancellation) of the existing lecture by administrator or lecturer.

### Business logic

- Access check
- Input checks
- Checking if attendance record for the lecture exists
- Deleting the course record

### Tests

`tests/delete_lecture.test.php`

1. `testAccessDeniedForNonAdminsAndNonLecturers` tests that non-admin and non-lecturer users are denied access.
2. `testPayloadMissing` tests that an error message is displayed when the required `lecture` POST parameter is missing.
3. `testLectureAttended` tests that an error message is displayed when the lecture has attendance records.
4. `testLectureDeletion` tests that a success message is displayed when the lecture is successfully deleted.