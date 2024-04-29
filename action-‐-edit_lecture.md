### File path

`src/actions/create_lecture.php`

### Description

This file performs creating a new lecture by administrator or lecturer.

### Business logic

- Access check
- Input checks
- Checking if lecture for similar timeframe for the course already exists
- Checking if lecture for similar timeframe for the lecturer already exists
- Checking if lecture for similar timeframe for the classroom already exists
- Updating a lecture record

### Tests

`tests/edit_lecture.test.php`

1. `testAccessDeniedForNonAdminNonLecturer` tests that non-admin and non-lecturer users are denied access.
2. `testPayloadMissing` tests that an error message is displayed when the required `lecture` POST parameter is missing.
3. `testEmptyTitle` tests that an error message is displayed when no lecture title is provided.