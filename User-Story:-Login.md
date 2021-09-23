# Description
This user story encompasses the design and development of the login component to the Email Client System (ECS) as it relates to the system.  
Login can be defined as an entry location for a system user.

**Priority** : High
  
**Risk** : Medium
* Security - account penetrated by party other than intended user

**Story Points** : 5

The following lists the objectives of the ECS UI effort.  
* Render user login page (this is the site's landing page)
  * Provide link to create new account
  * Provide username and password entry fields
    * Hide password entry from nearby spectators
* Create user account
  * Provide entry for user defined username
    * Prompt user if username already exist
  * Provide entry for user defined password
  * Create security questionnaire
    * Require at least 4 characters as answer 
  * Require all fields to be filled out before account create is complete
    * Display an error prompt when fields are left empty  
* Establish account nomenclature
  * Enforce username rules
    * example - only alphanumeric, dash, and underscores. Must have leading alphabetical character.
  * Hide password entry from nearby spectators
  * Enforce password rules
    * example - at least: 7 characters, 1 numeric, 1 uppercase, 1 lowercase, 1 non-alphanumeric
* Secure email account
  * Randomly generate security question after username/password entry during the time of login

_Acceptance Criteria_   
Input data fields to enter   
1) Username 
2) Password 
3) Re-enter Password 
4) Security question 
5) Security answer

# Priorities
Priorities are given as follows : Must, Should, Could, Might  
For deferring a task, priority may be set to "Wont"  
| Task                           | Points  | Priority  |
| :----------------------------- | :-----: | --------: |
| Render user login page         |    3    | Must      |
| Create user account            |    8    | Must      |
| Establish account nomenclature |    3    | Could     |
| Secure email account           |    1    | Should    |
