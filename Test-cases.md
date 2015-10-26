# Test case 1.1 Naviation to site

Navigation to site.

## Input

* Navigation to site

## Output

* Form for login

# Test case 1.2 Navigation to register

Register form

## Input

* Test case 1.1
* Click "Register new user"

## Output

* Form for register shows

# Test case 1.3 Register with no fields

Cannot register with empty fields

##Input

* Test case 1.2
* Click "Register"

## Output

* Error message "Username must be at least three characters long" and "Password must be at least six characters long" shows
* Register form shows

# Test case 1.4 Register with passwords not matching

## Input

* Test case 1.2
* Enter a valid name
* Enter a valid password (leave the repeat empty)
* Click "Register" button

## Output

* Message "Passwords do not match" message shows
* The name is filled in

# Test case 1.5 Register new user

## Input

* Test case 1.2
* Enter a valid name
* Enter valid passwords
* Click "Register"

## Output

* Login page shows
* Name is filled in
* message "Username registered" shows

# Test case 1.6 Login

## Input

* Test case 1.1
* Enter a valid name
* Enter a valid password

## Output

* A list of tasks is presented
* Logout form shows
* An option "New task" shows

# Test case 1.7 Show create new task

## Input

* Test case 1.6
* Click "New task"

## Output

* Shows a form to create a new task

# Test case 1.8 Create a new task with empty fields

## Input

* Test case 1.7
* Click "Add"

## Output

* message "Title cannot be empty" shows

# Test case 1.9 Create new task

## Input

* Test case 1.7
* Enter a task
* Enter details if you want
* Click "Add"

## Output

* List of task shows with the new task inte the "Unfinished" area

# Test case 2.0 Many tasks

## Input

* Test case 1.9
* Test case 1.9
* Test case 1.9

## Output 

* List of tasks are shown in the "Unfinished" area
* Options underneath each task is shown(Edit, Delete, Finish)

# Test case 2.1 Show Task

## Input

* Test case 1.6
* Click on a task title

## Ouput

* Details of the task is shown
* Options underneath the task is shown(Edit, Delete, Finish)

# Test case 2.2 Edit task

## Input

* Test case 1.6
* Click on "Edit" under a task

## Output

* A form is shown where the user can edit the task

# Test case 2.3 Delete task

## Input

* Test case 1.6
* Click on "Delete" under a task

## Output

* The list of tasks is shown
* The task whose "Delete"-button was pressed is gone

# Test case 2.4 Finish a task

## Input

* Test case 1.6
* Click "Finish" under a task

## Output

* List of tasks is shown
* Finished task is in the "Finished" side

# Test case 2.5 Unfinish a task

* Test case 1.6
* Click "Unfinish" under a task

## Output

* List of tasks is shown
* Unfinished task is in the "Unfinished" side