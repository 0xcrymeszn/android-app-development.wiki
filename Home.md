# Daily Task Tracker Android Application

## Project Overview

The goal of this project is to develop a simple Android application that helps users organize their daily responsibilities and keep track of tasks that need to be completed.

Whether someone is managing school assignments, work responsibilities, or personal errands, keeping track of everything can sometimes become overwhelming. Although there are already task management applications available, many include features that the average user may not need.

My application will focus on providing a straightforward way to create, organize, and complete tasks without requiring complicated settings or account registration.

## Business Problem

Managing daily responsibilities can become difficult when tasks are scattered across handwritten notes, calendars, and other applications.

People may forget important deadlines or have trouble determining which responsibilities should be completed first.

The Daily Task Tracker application aims to solve this problem by providing a centralized location where users can manage their responsibilities, review upcoming deadlines, and track completed tasks.

The primary goal is to improve personal organization while keeping the application simple and accessible.

## Planned Application Features

The initial version of the application will include the following features:

* **Task Creation:** Allow users to create tasks with a title and optional description.
* **Task Management:** Edit or delete existing tasks.
* **Task Completion:** Mark tasks as completed using checkboxes.
* **Due Dates:** Assign deadlines to individual tasks.
* **Task Organization:** Separate today's tasks from upcoming tasks.
* **Local Data Storage:** Save tasks directly on the Android device so they remain available after closing the application.
* **Simple Navigation:** Provide an interface that is easy to understand and navigate.

### Potential Future Features

Depending on development progress, additional features may include:

* Task categories
* Priority levels
* Reminder notifications
* Task filtering and sorting

These features are not required for the initial version of the application.

## Development Tools and Technologies

I plan to use the following technologies throughout the project.

| Technology       | Purpose                                              |
| ---------------- | ---------------------------------------------------- |
| Android Studio   | Primary development environment                      |
| Kotlin           | Programming language used to develop the application |
| Jetpack Compose  | Create the application's user interface              |
| Room Database    | Store task information locally                       |
| GitHub           | Manage source code and document project progress     |
| Android Emulator | Test the application on virtual Android devices      |
| Pen and Paper    | Create initial application wireframes                |

I selected these tools because they are commonly used in modern Android development and provide an opportunity to gain practical experience developing native Android applications.

## Application Design and Wireframes

Before beginning development, I will create wireframes to plan the application's layout and navigation.

The initial wireframes will be drawn by hand using pen and paper. Afterward, I will create digital versions to help visualize the final design.

The application will initially have three primary screens.

### 1. Home Screen

The home screen will display the user's tasks.

Planned elements include:

* Application title
* Today's tasks
* Upcoming tasks
* Checkboxes to mark tasks as completed
* Button to create a new task

### 2. Add Task Screen

This screen will allow users to enter information about a new task.

Planned elements include:

* Task title
* Task description
* Due date
* Save button
* Cancel button

### 3. Task Details Screen

This screen will allow users to review and manage existing tasks.

Planned elements include:

* Task title and description
* Due date
* Completion status
* Edit button
* Delete button

The wireframes will help identify possible navigation problems and layout improvements before development begins.

### Wireframe Documentation

**Hand-Drawn Wireframe:** To be added after completing the initial sketch.

**Digital Wireframe:** To be added after creating the digital version.

These designs may change as the application is developed and tested.

## Application Design and Security

The application will focus on simplicity and ease of use.

Users should be able to open the application, review their responsibilities, and create or complete tasks without navigating through unnecessary menus.

The initial version will not require internet access or user registration.

Task information will be stored locally using Android's Room database library.

This approach reduces the complexity of development while allowing the application to function without an internet connection.

Testing will use fictional tasks rather than sensitive personal information.

## Development Plan

### Phase 1: Planning and Research

Identify the application's purpose, target users, required features, and development tools.

Create initial hand-drawn and digital wireframes to establish the application's layout.

### Phase 2: User Interface Development

Use Android Studio, Kotlin, and Jetpack Compose to develop the application's primary screens.

Focus on creating a functional interface with basic navigation.

### Phase 3: Task Management Functionality

Implement the application's primary features, including:

* Creating tasks
* Editing tasks
* Deleting tasks
* Marking tasks as completed
* Assigning due dates

### Phase 4: Local Data Storage

Integrate the Room database library to save and retrieve task information.

Verify that tasks remain available after the application is closed and reopened.

### Phase 5: Testing and Improvements

Test the application using the Android Emulator.

Evaluate navigation, task management functionality, data storage, and overall usability.

Fix any problems identified during testing.

If time permits, explore additional features such as categories or reminder notifications.

## Role of GitHub

GitHub will serve as the central location for managing the application's source code and documenting development progress.

I will use GitHub to:

* Maintain version history
* Store application source code
* Document development milestones
* Track improvements and issues
* Maintain project documentation through the Wiki

As development progresses, the repository will provide a record of the decisions, challenges, and improvements made throughout the project.

## Expected Benefits

The primary benefit of the Daily Task Tracker application will be helping users stay organized and manage their responsibilities more efficiently.

By providing a simple way to record tasks, track deadlines, and mark completed activities, the application can reduce the likelihood of overlooking important responsibilities.

From a development perspective, the project will provide practical experience with Android Studio, Kotlin, user interface design, local databases, and application testing.

## Project Status

**Current Stage:** Planning and application design.

**Application:** Daily Task Tracker

**Development Platform:** Android

**Primary Development Tools:** Android Studio, Kotlin, and Jetpack Compose

**Current Objectives:**

* Finalize application requirements.
* Create initial hand-drawn wireframes.
* Convert the wireframes into digital designs.
* Begin developing the application's interface.

This Wiki will be updated throughout the course to document application features, development milestones, testing results, and lessons learned.

## Conclusion

This project will provide an opportunity to apply Android development concepts while creating an application that serves a practical purpose.

Rather than attempting to develop a complicated application with numerous features, I want to focus on building a smaller application that functions reliably and is easy to use.

By the end of the course, my goal is to have a functional Android application that allows users to create, manage, and complete daily tasks while demonstrating the skills I have learned throughout the semester.
