# Description
This user story encompasses the design and development of the login component to the Email Client System (ECS) as it relates to the system.  
Login can be defined as an entry location for a system user.
  
The following lists the objectives of the ECS UI effort.  
* Create user account
  * Provide entry for user defined username
  * Provide entry for user defined password
* Securely access email account
  * Enforce username rules
    * example - only alphanumeric, dash, and underscores
  * Hide password entry from nearby spectators
  * Enforce password rules
    * example - at least: 7 characters, 1 numeric, 1 uppercase, 1 lowercase, 1 non-alphanumeric

**Acceptance Criteria**   
Input data fields to enter   
1) Username 
2) Password 
3) Re-enter Password 
4) Security question 
5) Security answer

Username data field specifications - TBD for specifications

Password data field specifications - At least 7 characters, 1 number, 1 uppercase letter, 1 lowercase letter, one special character

Security questions drop-down - TBD for content

Security Answer data field specifications - at least 4 characters

All fields are required data fields - error alert should be shown if user clicks on Submit with any of the fields left blank " cannot be empty"

User should be prompted if username entered already exists in the system - error message

"Username taken - please enter another username"

# Risk

# Priorities

