### File path

`src/actions/delete_classroom.php`

### Description

This file performs deletion of an existing classroom by administrator.

### Business logic

- Access check (only admin allowed)
- Input checks
- Deleting a classroom record

### Tests

`tests/delete_classroom.test.php`

1. `testAccessDeniedForNonAdmins` tests that non-admin users are denied access.
2. `testPayloadMissing` tests that an error message is displayed when the required `classroom` POST parameter is missing.
3. `testClassroomDeletion` tests that a success message is displayed when the classroom deletion is successful.