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

#Test case 1.7 Show create new task

## Input

* Test case 1.6
* Click "New task"

## Output

* Shows a form to create a new task