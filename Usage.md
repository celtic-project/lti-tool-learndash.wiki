An LTI connection must be configured in both the LTI platform (typically a VLE/LMS) and within WordPress (LearnDash).

This should then allow an instructor to add an LTI link Within the platform.  This link should include a custom parameter named `course` with a value of the slug for the LearnDash course to be accessed when it is launched; for example:

```
course=mylearndashcourse
```

If the slug value to use is not known, contact the provider of the LearnDash service; the value is set by the LearnDash administrator in the settings for the course.  It also appears in the URL when viewing the course, for example:

```
https://learndash.server/courses/mylearndashcourse/
```

If more than one course is available to an LTI platform, then they can be accessed by creating multiple links each with a different slug value in the `course` custom parameter.
