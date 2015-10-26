# UC 1 Login

## Login
Main scenario

* User goes to login
* User enters information that the system needs
* System logs user in

## Alternative Scenarios

* 3A wrong information input
 * 1.System displays error message(s)
 * 2.Main scenario step 2

# UC 2 Register

## Register
Main scenario

* User goes to register
* User enters information that the system needs
* System saves information

## Alternative Scenarios

* 3A wrong information input
 * 1.System displays error message(s)
 * 2.Main scenario step 2

# UC 3 Make task

## Precondition
User is authenticated

## Main scenario
* User choose to create a new task
* System asks for task information
* User enters task information
* System shows the list with the new task

## Alternative Scenarios
* 3A Task could not be created
 * 1. System shows error message(s)
 * 2. Back to Main scenario step 2

# UC 4 Edit task

##Precondition
User is authenticated

##Main scenario
* User choose edit on one of the tasks
* System shows task information
* User enters new information
* System shows the list of tasks with the edited

## Alternative Scenarios
* 3A Could not be edited
 * 1.System shows error message(s)
 * 2.Back to Main scenario step 2

# UC 5 Mark task as finished

##Precondition
User is authenticated

##Main scenario

* User choose finish on a task
* System moves the task to the list of finished tasks

# UC 6 Delete task

##Precondition
User is authenticated

##Main scenario

* User choose to delete a task
* System removes the task from the list

