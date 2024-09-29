## Vision and Scope
Author:  Parima Sangsirakoup   
Revised: 29-9-2024

## Background

We all encounter queues or waiting lines at restaurants, hospitals, salons, government offices, and other venues.  This results in wasted time and frustration for customers, loss of reputation for service providers, and lost business when customers leave.  A variety of hardware and software solutions are available to address this problem, ranging from a simple paper-based "take a number" device to software that assigns queue numbers, enables monitoring of queue status, and can be used by managers to review or improve service allocation.

Our queue management system addresses this need by providing a user-friendly platform where users can track queues for various places, such as restaurants, hospitals, and salons. Through this system, users can browse different venues and view the availability of each one.

On the other side, business owners can manage their queues and keep track of upcoming queues. Additionally, our platform allows venue owners to submit a request to list their business on our website, streamlining their queue management process.


### Stakeholders and Their Interests


|Stakeholder | Major Interests | Value |
|------------| -- | --
|Customers | An easy queue tracking and notifications reminders so they don’t have to wait unnecessarily or forget their appointment. | Time-saving and avoiding missed appointments.
|Business Owners | Easy acquisition of customer queues, efficient queue management, and increased popularity of their business. | Simplified |operations

</div>

## Vision

For the KU community
who want to conduct surveys and polls within the community,
and who may wish to specify start/end dates for a survey or poll,
our product is an easy to use web application that 
provides ability to submit a choice on poll items,
and view or modify one's choice any time during a polling period.

Our product provides a simple web interface for creating polls,
responding to polls, and allows everyone to see the results 
of a poll or survey.


## Additional Detail

The opening and closing dates for each poll/survey question are optional.  
A question is not visible to web visitors before the opening date,
and responding or modifying an existing response is not allowed after
the closing date, but the poll/survey and results can be 
viewed after the closing date.

## Alternative Solutions

There are other free and paid web-based applications for conducting polls and surveys as described in the [Background](#background).
Two such products are:

* Google Forms - has several types of survey items including multiple choice, matrix, short answer, and free-form long answer. The form owner can manually enable/disable collecting responses and limit the scope to a Google organization (only for G-Suite customers), but cannot specify start/end dates.

* Survey Monkey - has several types of survey items and limit poll dates, but free version has many limitations.

## Main Features

1. Poll or survey questions have multiple choices where the respondent chooses one. Each poll question can have its own specific start and end date (the polling period). If not specified then a poll remains open indefinitely.
2. Authenticated users can submit a response to any poll question during the polling period.
3. A user can revisit a poll page to view his/her response, and can change it during the polling period.
4. No responses or change to a response are allowed after a poll's end date.
5. Poll questions are not visible before a poll's starting date.
6. Anyone can view the results of a poll question at any time after the starting date, but only authorized users can vote for a poll. 
7. The application will be portable with a simple installation procedure.

## Optional Features For Staged Release

These features will not be in the initial release, but may be added to future releases.

1. Any authorized person can create poll or survey questions with multiple choices and a specified start and end date (the polling period). These date are optional; if not specified then a poll remains open indefinitely.
2. Other poll item formats, such as linear scale (e.g. 1-5), ability to select multiple responses, or short answer poll questions.
3. Use OAuth for authentication as an alternative to username and password.

## Features Not To Be Implemented

1. Limiting responses based on IP address or a list of allowed usernames or email addresses.
2. User interface for adding "users" with username and password. The framework provides two mechanisms for this:
   - admin interface to add users and passwords
   - a data import function that can import user data from a JSON or CSV file


## References

1. [Edvantis](https://www.edvantis.com/blog/project-vision-in-software-development/) a suggestions on creating a vision.
2. [Stellman and Greene](https://cpske.github.io/ISP/vision/Project-Planning-Stellman-and-Greene.pdf) software project planning.
