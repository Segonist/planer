# Planer

## Web app

### Main screen
- list of tasks, sortable by clicking header labels
- checkbox always visible
- right bottom new task buttun

### Task screen
- delete button
- completed checkbox left from the title
- editing simple by clicking the field
- save by clicking some "save button" that will appear on every change
- fields:
    - status (to do, in progress, completed)
    - category
    - deadline
    - title
    - description (markdown)

### New task
- creates new blank task and open [task screen](#task-screen)
- save button always visible until clicked for the first time

### Categories
- list of categories
- button for edit and delete
- cannot delete if category is assigned to at least one task

### Login/Register
- fields:
    - username
    - password
    - repeat password (exclusive to register)

### TODO
- Main screen
    - [ ] List of hardcoded tasks
    - [ ] Click on task opens Task screen
    - [ ] Sortable list
    - [ ] Add new task button opens Task screen with special property, [see new task](#new-task)
    - [ ] Data for the list is being pulled from the database
    - [ ] Add new task creates database entry
- Task screen
    - [ ] Screen is displaying data from given task (ID in GET request from URI)
    - [ ] Fields are editable
    - [ ] Category can be created from the field dropdown
    - [ ] On every edit save button appears
    - [ ] Delete button
    - [ ] Data is being pulled from the database
    - [ ] Save and delete buttons interact with database
- Categories screen
    - [ ] List of hardcoded categories
    - [ ] Category name is a field, saved after losing focus
    - [ ] Popup that prevents delete of category with tasks assigned
    - [ ] Editing and deletion is connected to database
- Login/Registration
    - [ ] Login screen accepting admin fro password and username
    - [ ] Mockup of register screen
    - [ ] Both screens are connected to database

## Desktop app

## Mobile app