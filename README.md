# Form Validation Project

A simple Registration Form built using HTML, CSS, and JavaScript with real-time form validation.

## Features

* Name field validation
* Email format validation using Regular Expressions (Regex)
* Password validation with security requirements
* Real-time error messages
* Submit button remains disabled until all fields are valid
* User-friendly interface

## Validation Rules

### Name

* Cannot be empty

### Email

* Must be in a valid email format
* Example:

  * `user@gmail.com` ✅
  * `usergmail.com` ❌

### Password

The password must contain:

* At least one uppercase letter
* At least one lowercase letter
* At least one number
* At least one special character
* Minimum length of 6 characters

Example:

```text
Password@123
```

## Technologies Used

* HTML5
* CSS3
* JavaScript

## How It Works

1. User enters their Name, Email, and Password.
2. JavaScript validates each field in real time.
3. Error messages are displayed for invalid inputs.
4. The Submit button remains disabled until all validations pass.
5. On successful validation, the form can be submitted.

## Concepts Practiced

* DOM Manipulation
* Event Listeners
* Form Validation
* Regular Expressions (Regex)
* Conditional Statements
* JavaScript Functions
* Real-Time User Feedback

## Author

Arjun
