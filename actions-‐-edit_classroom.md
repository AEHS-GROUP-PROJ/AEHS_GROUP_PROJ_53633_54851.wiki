### File path

`src/actions/edit_classroom.php`

### Description

This file performs updating of an existing classroom by administrator.

### Business logic

- Access check (only admin allowed)
- Input checks
- Checking if classroom already exists
- Updating a classroom record

### Tests

`tests/edit_classroom.test.php`

1. `testClassroomAlreadyExists` tests that an error message is displayed when a classroom with the same title already exists.
2. `testClassroomUpdate` tests that a success message is displayed when the classroom update is successful.