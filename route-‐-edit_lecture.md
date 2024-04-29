# edit_lecture (route)

## File

`routes/edit_lecture.html`

## Access

This route can be accessed by administrators and lecturers.

## Description

This route renders a form allowing to update an existing lecture record. The form includes following fields:

* Lecture title
* Lectures planned time
* Course (select)
* Lecturer (select)
* Location (select)

The form does not allow to submit a lecture having planned time that intersects with an existing lecture for the course/lecturer or location.