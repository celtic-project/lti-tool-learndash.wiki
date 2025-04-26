An LTI connection must be configured in both the LTI platform (typically a VLE/LMS) and within WordPress (LearnDash).

This should then allow an instructor to add an LTI link within the platform.  This link should include a custom parameter named `course` with a value of the slug for the LearnDash course to be accessed when it is launched; for example:

```
course=mylearndashcourse
```

If the slug value to use is not known, contact the provider of the LearnDash service; the value is set by the LearnDash administrator in the settings for the course.  It also appears in the URL when viewing the course, for example:

```
https://learndash.server/courses/mylearndashcourse/
```

If more than one course is available to an LTI platform, then they can be accessed by creating multiple links each with a different slug value in the `course` custom parameter.

If any of the LTI platforms connecting to WordPress (LearnDash) do not support the inclusion of custom parameters in their launch messages, then enabling the *Accept custom parameters in launch URL?* option on the Settings page, will allow the `course` custom parameter to be passed in the message URL; for example:

```
https://learndash.server/?lti-tool&custom_course=mylearndashcourse
```

Note that this option requires version 5.2.0 (or later) of the ceLTIc LTI Library plugin to be installed.
