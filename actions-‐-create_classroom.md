### File path

`src/actions/create_classroom.php`

### Description

This file performs creating a new classroom by administrator.

### Business logic

- Access check (only admin allowed)
- Input checks
- Checking if classroom already exists
- Creating a classroom record

### Tests

`tests/create_classroom.test.php`

1. `testAccessDeniedForNonAdmins` tests that non-admin users are denied access.
2. `testPayloadMissing` tests that an error message is displayed when the required `title` and `location` POST parameters are missing.
3. `testTitleValidation` tests that an error message is displayed when the `title` POST parameter is empty.
4. `testLocationValidation` tests that an error message is displayed when the `location` POST parameter is empty.