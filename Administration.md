This plugin is an extension of the *LTI Tool* module and so this documentation merely supplements the existing [Administation guide](https://github.com/celtic-project/wordpress-lti/wiki/Administration).

## Settings

The default settings page is adapted by hiding the following options and setting their default values:

* *Delete LTI blogs on platform delete?* - disabled
* *Hide Add User menu?* - enabled
* *Hide My Sites menu?* - enabled
* *Default username format* - email address
* *Save email addresses?* - enabled

and by adding the following option:

* *Default progress to send*

The following progress levels are supported:

* *None* - no reporting of progress
* *Completion of course only* - only report when a course has been completed
* *Completion of lessons only* - report when a lesson is completed; for example, when 1 of 5 lessons have been completed an outcome of 0.2 will be sent to the LTI platform
* *Completion of topics only* - report when a topic is completed; for example, when 5 of 20 lessons have been completed an outcome of 0.25 will be sent to the LTI platform
* *Completion of both topics and lessons* - report when a topic or lesson is completed; for example, when 1 of 5 lessons and 5 of 20 topics have been completed, an outcome of 0.24 will be sent to the LTI platform

## Platforms

The configuration of a platform includes the following additional options:

* *Progress to be sent* - progress to be reported to the LTI platform
* *Registered LearnDash Courses* - select all the courses which the platform is permitted to access
