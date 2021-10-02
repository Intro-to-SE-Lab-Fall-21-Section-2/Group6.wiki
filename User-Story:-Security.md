# Description
This user story encompasses the design and development of the security component to the Email Client System (ECS) as it relates to the system.  
Security can be defined as hardening the access to a specific role or user of the system.

**Priority** : Medium
  
**Risk** : High
* Security - account penetrated by party other than intended user

**Story Points** : 3

| Objectives                     | 
| :----------------------------: |
| Establish account nomenclature |
| Secure email account            |

**Task Breakdown** :
* Establish account nomenclature
  * Enforce username rules
    * example - only alphanumeric, dash, and underscores. Must have leading alphabetical character.
  * Hide password entry from nearby spectators
  * Enforce password rules
    * example - at least: 7 characters, 1 numeric, 1 uppercase, 1 lowercase, 1 non-alphanumeric
* Secure email account
  * Randomly generate security question after username/password entry during the time of login

**Sequence Diagram** :

![](https://github.com/Intro-to-SE-Lab-Fall-21-Section-2/Group6/blob/master/SequenceDiagrams/Security.png)