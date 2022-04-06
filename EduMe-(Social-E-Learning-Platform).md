# Software Requirements Specification

## Functional Requirements
1. The system shall use an authentication mechanism for all interactions with the system.
1. Users shall be able to create an account with their Google account.
1. Users shall be able to create an account with their Facebook account.
1. Users shall be able to create an account with their personal information (first name, last name, age) and username, email and password.
1. When a user creates an account, the system shall check whether a given username and email are in use.
1. When a user creates an account successfully, the system shall send a successful account creation email to the user. 
1. If the given username is in use, then the system shall display an error message “The provided username is currently in use, please choose a different username” to the user.
1. If the given email is in use, then the system shall display an error message “The provided email is currently in use, please choose a different email” to the user.
1. Users shall be able to log in to the system by using their username and password.
1. Users shall be able to log in to the system with their Google account.
1. Users shall be able to log in to the system with their Facebook account.
1. Users shall be able to reset her/his password.
1. When a user request to reset her/his password, the system shall send "reset password" link to the user's email.
1. While a user is in the password reset page, the system shall enable the user to change her/his password.
1. Users shall be able to follow a topic tag that they are interested in after first login.
1. When a user followed a topic tag, the system shall recommend other topics that can be related to the chosen topic.
1. Users shall be able to add a bio to their profile.
1. Users shall be able to see a main page that is composed of courses that share the same topic tags with the user.
1. Users shall be able to display details of a course.
1. While a user is in the detail page of a course, the system shall enable the user to watch introduction video of the course.
1. While a user is in the detail page of a course, the system shall display the course's topic tags.
1. While a user is in the detail page of a course, the system shall display how many users have enrolled to the course.
1. While a user is in the detail page of a course, the system shall display syllabus of the course.
1. While a user is in the detail page of a course, the system shall display brief information about the course.
1. While a user is in the detail page of a course, the system shall display information about the instructors.
1. While a user is in the detail page of a course, the system shall enable the user to enroll the course.
1. Users shall be able to see their enrolled courses.
1. While a user is in the detail page of an enrolled course, the system shall display sections of the course.
1. While a user is in the detail page of an enrolled course, the system shall enable the user to choose a section.
1. While a user is in the section of an enrolled course, the system shall enable the user to watch the video of that section.
1. While a user is in the section of an enrolled course, the system shall display information about that section.
1. While a user is in the detail page of an enrolled course, the system shall enable a user to view forum of the course.
1. While a user is in the forum page of an enrolled course, the system shall display questions that are asked by other users of the course.
1. While a user is in the forum page of an enrolled course, the system shall enable the user to view thread of a chosen question.
1. While a user is in the forum page of an enrolled course, the system shall enable the user to ask a new question.
1. While a user is in the thread page of a question, the system shall display comments of other users to the question.
1. While a user is in the thread page of a question, the system shall enable the user to add a 250 characters length comment to that thread.
1. Users shall be able to view the profile of another user in the system.
1. While a user is in the profile page of another user, the system shall display bio information and followed tags of that user.
1. Users shall be able to rewind a video.
1. Users shall be able to fast forward a video.
1. Users shall be able to change the speed of a video to 0.5x, 0.75x, 1.0x, 1.25x, 1.50x, 2.0x.
1. Users shall be able to resize video frame.
1. Users shall be able to see length of the video in "hh:MM:ss" format.
1. When a user encounters a topic tag in the user interface, the system shall enable the user to follow that topic tag.
1. Users shall be able to search for a courses by entering a keyword.
1. When a user searches for a keyword, then the system shall list relevant courses by the given keyword.


## Use Case Diagram

<img width="502" alt="Screenshot 2022-04-06 at 01 27 03" src="https://user-images.githubusercontent.com/13809967/161861188-83e74e03-b27a-4d61-a127-8f089b8990d2.png">

## Non-Functional Requirements

1. The system should be available 99% of the time.
1. The system operations shouldn’t take longer than 5 seconds 99% of the time.
1. The system shall be developed with microservice architecture.
1. Frontend will be coded using ReactJS.
1. Backend will be coded using Python Django Framework.
1. The system will be running on AWS Cloud Services.
1. Github will be used as a version control system.
1. Trello and Github will be used as a task manager.
1. Slack will be used as a main communication tool.
1. MySQL will be used as a RDBMS.


# Mockups

<img width="643" alt="Screenshot 2022-04-06 at 00 28 30" src="https://user-images.githubusercontent.com/13809967/161852750-7daac613-222a-404d-a6cf-434eebf41f7e.png">

Requirements: 12

<img width="643" alt="Screenshot 2022-04-06 at 00 36 11" src="https://user-images.githubusercontent.com/13809967/161853729-df6a7780-5ebc-4361-8e26-11e9a3fef4c4.png">

Requirements: 13, 15

<img width="643" alt="Screenshot 2022-04-06 at 00 37 35" src="https://user-images.githubusercontent.com/13809967/161853917-d17284ab-73cd-400b-a3ff-1a7419454aef.png">

Requirements: 16, 17, 18, 19, 20, 21, 22, 23

<img width="643" alt="Screenshot 2022-04-06 at 00 39 23" src="https://user-images.githubusercontent.com/13809967/161854125-60af4790-709b-465f-9047-969860479366.png">

Requirements: 25, 26, 29

<img width="643" alt="Screenshot 2022-04-06 at 00 40 05" src="https://user-images.githubusercontent.com/13809967/161854225-17145dd7-8492-4f5d-a63f-94270c5a4f41.png">

Requirements: 27, 28

<img width="643" alt="Screenshot 2022-04-06 at 00 43 10" src="https://user-images.githubusercontent.com/13809967/161854652-603b426b-8eab-41e6-a884-435ad0cb3c84.png">

Requirements: 29, 30, 32

<img width="643" alt="Screenshot 2022-04-06 at 00 46 18" src="https://user-images.githubusercontent.com/13809967/161855051-309f5a0f-2c39-403f-bfa1-70d4c0110edd.png">

Requirements: 31, 33, 34

<img width="643" alt="Screenshot 2022-04-06 at 00 47 31" src="https://user-images.githubusercontent.com/13809967/161855193-adf33c6f-1334-4ff8-bf6a-8530740886e8.png">

Requirements: 35, 36

<img width="643" alt="Screenshot 2022-04-06 at 00 48 51" src="https://user-images.githubusercontent.com/13809967/161855350-43d64a1b-e62b-4d29-938b-6b26e4dc135c.png">

Requirements: 24

<img width="643" alt="Screenshot 2022-04-06 at 00 49 10" src="https://user-images.githubusercontent.com/13809967/161855402-c99504cc-8ad3-45d1-9c7b-db9ea2e8cf5e.png">

Requirements: 43, 44

# Software Design Artifacts

<img width="823" alt="Screenshot 2022-04-06 at 01 33 58" src="https://user-images.githubusercontent.com/13809967/161861972-ec00ab4d-0e09-4ed5-8268-1b38abf8f624.png">

(Login to the system activity diagram)

Requirements: 9, 10

<img width="792" alt="Screenshot 2022-04-06 at 01 38 15" src="https://user-images.githubusercontent.com/13809967/161862460-b75571bd-cc4e-49f1-ab54-77a8120d0b73.png">

(Reset password activity diagram)

Requirements: 12, 13, 14

<img width="709" alt="Screenshot 2022-04-06 at 01 40 39" src="https://user-images.githubusercontent.com/13809967/161862693-ef385ba7-765f-461a-b294-6c9eadc688e7.png">

(Login to the system sequence diagram)

Requirements: 9, 10
