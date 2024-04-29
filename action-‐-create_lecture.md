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

`tests/create_lecture.test.php`

1. `testEmptyTitle` tests that an error message is displayed when no lecture title is provided.
2. `testLectureStartsEarlierThanTomorrow` tests that an error message is displayed when the lecture is scheduled earlier than tomorrow.
3. `testInvalidCourse` tests that an error message is displayed when invalid course value is provided.
4. `testCourseAlreadyHasLectureAtThisTime` tests that an error message is displayed when there’s a timeframe overlap with another existing lecture.