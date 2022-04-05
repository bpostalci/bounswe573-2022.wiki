# Software Requirements Specification

## Functional Requirements
* The system shall use an authentication mechanism for all interactions with the system.
* Users shall be able to create an account with their Google account.
* Users shall be able to create an account with their Facebook account.
* Users shall be able to create an account with their personal information (first name, last name, age) and username, email and password.
* When a user creates an account, then the system shall check whether a given username and email are in use.
* If the given username is in use, then the system shall display an error message “The provided username is currently in use, please choose a different username” to the user.
* If the given email is in use, then the system shall display an error message “The provided email is currently in use, please choose a different email” to the user.
* Users shall be able to log in to the system by using their username and password.
* Users shall be able to reset her/his password.
* When a user request to reset her/his password, the system shall send a link to the user's email.
* While a user is in the password reset page, the system shall enable the user to change her/his password.
* Users shall be able to follow a topic tag that they are interested in after first login.
* When a user followed a topic tag, the system shall recommend other topics that can be related to the chosen topic.
* Users shall be able to add a bio to their profile.
* Users shall be able to see a main page that is composed of courses that share the same topic tags with the user.
* Users shall be able to display details of a course.
* While a user is in the detail page of a course, the system shall enable the user to watch introduction video of the course.
* While a user is in the detail page of a course, the system shall display the course's topic tags.
* While a user is in the detail page of a course, the system shall display how many users have enrolled to the course.
* While a user is in the detail page of a course, the system shall display syllabus of the course.
* While a user is in the detail page of a course, the system shall display brief information about the course.
* While a user is in the detail page of a course, the system shall display information about the instructors.
* While a user is in the detail page of a course, the system shall enable the user to enroll the course.
* Users shall be able to see their enrolled courses.
* While a user is in the detail page of an enrolled course, the system shall display sections of the course.
* While a user is in the detail page of an enrolled course, the system shall enable the user to choose a section.
* While a user is in the section of an enrolled course, the system shall enable the user to watch the video of that section.
* While a user is in the section of an enrolled course, the system shall display information about that section.
* While a user is in the detail page of an enrolled course, the system shall display forum (questions and answers) of the course.
* While a user is in the forum page of an enrolled course, the system shall display questions that are asked by other users of the course.
* While a user is in the forum page of an enrolled course, the system shall enable the user to view thread of a chosen question.
* While a user is in the thread page of a question, the system shall display comments of other users to the question.
* While a user is in the thread page of a question, the system shall enable the user to add a 250 characters length comment to that thread.
* Users shall be able to view the profile of another user in the system.
* While a user is in the profile page of another user, the system shall display bio information and followed tags of that user.
* Users shall be able to rewind a video.
* Users shall be able to fast forward a video.
* Users shall be able to change the speed of a video to 0.5x, 0.75x, 1.0x, 1.25x, 1.50x, 2.0x.
* When a user encounters a topic tag in the user interface, the system shall enable the user to follow that topic tag.
* Users shall be able to search for a courses by entering a keyword.
* When a user searches for a keyword, then the system shall list relevant courses by the given keyword.


## Use Case Diagram