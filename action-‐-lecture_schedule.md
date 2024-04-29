# Tests

1. `testAccessDeniedForNonAdminsAndNonLecturers` tests that non-admin and non-lecturer users are denied access.
2. `testPayloadMissing` tests that an error message is displayed when the required `lecture` POST parameter is missing.
3. `testLectureAttended` tests that an error message is displayed when the lecture has attendance records.
4. `testLectureDeletion` tests that a success message is displayed when the lecture is successfully deleted.