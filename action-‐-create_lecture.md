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
- Creating a lecture record

### Tests

`tests/create_classroom.test.php`

1. `testAccessDeniedForNonAdmins` tests that non-admin users are denied access.
2. `testPayloadMissing` tests that an error message is displayed when the required `title` and `location` POST parameters are missing.
3. `testTitleValidation` tests that an error message is displayed when the `title` POST parameter is empty.
4. `testLocationValidation` tests that an error message is displayed when the `location` POST parameter is empty.