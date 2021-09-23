# Description
This user story encompasses the design and development of the login component to the Email Client System (ECS) as it relates to the system.  
Login can be defined as an entry location for a system user.

**Priority** : High
  
**Risk** : Medium
* Security - account penetrated by party other than intended user

**Story Points** : 5

| Objectives                     | Points  | Priority  |
| :----------------------------- | :-----: | --------: |
| Render user login page         |    3    | Must      |
| Create user account            |    8    | Must      |
| Establish account nomenclature |    3    | Could     |
| Secure email account           |    1    | Should    |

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