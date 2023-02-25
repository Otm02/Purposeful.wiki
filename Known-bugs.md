**Before starting to fix a bug, create an issue on GitHub and tag it `bug`, then create a branch for the fix. This issue should match the task associated with your user story for fixing bugs**

# To Be Fixed in Current Sprint
## User Story ID017
As a user, I want to be able to remove any idea that I have previously posted from the Purposeful application so that it no longer exists

**Known Bugs**
* When requesting to delete an idea, users can currently delete any idea given they have the UUID of the specific idea even if it doesn't belong to them.
* Suggested fix - add a check in the controller method that the current username of the logged in user matches the owner of the idea

## User Story ID016
As a user, I want to be able to modify the details of any idea that I have posted it so that my idea can be changed over time 

**Known Bugs**
* When requesting to modify an idea, users can currently modify any idea given they have the UUID of the specific idea even if it doesn't belong to them. 
* Suggested fix - add a check in the controller method that the current username of the logged in user matches the owner of the idea


## User Story ID002
As a moderator, I want to modify the details of my account so that they contain my updated information

**Known Bugs**
* When requesting to change a password, the person is not required to enter their old password. 
* Suggested fix - this could be done on the frontend by getting the username from the token the logged in user has, but requiring them to enter their old password to authenticate access to the endpoint. Could also be done at backend level

## User Story ID003
As any type of user, I want to be able to login to the purposeful application with my account so that I can access the services available to me.

**Known Bugs**
- We need to change the endpoint for logging in to be /api/login

## Task T003
Design and implement the domain model

**Known Bugs**
* The association between `AppUser` and `Role` (`RegularUser`/`Moderator`/`Owner`) is currently bidirectional, but the direction from `AppUser` to `Role` is not maintained and we shouldn't have bidirectional associations. So we should remove that direction and keep the direction from `Role` to `Appuser` (`OneToMany`).
* After making it unidirectional, we need to add the tag `@OnDelete` to the `OneToMany` to ensure that when an app user is deleted, its role is also deleted.

## Task T032
Create the necessary DTO objects to create a new user account

**Known Bugs**
* It is not really a bug and it is currently working. However, it would be cleaner to move the method `convertToDto` from the util class to the DTO class and make it static. 

# To Be Fixed in Future Sprint

## Security and Authentication
**Known Bugs**
* To expose the endpoint for creating a user account, we removed it from the security filter chain. When we build the frontend, we will create an authority called client that will allow the frontend server to send requests to create new accounts, but no one else. 

## Email Verification
**Known Bugs**
* Right now, when creating an account or when modifying the email of an account, the email verification process is minimal. The syntax is accurately verified as a first layer of security. An email validation however is not sent to the email.
* Suggested fix - We can follow this tutorial: https://www.baeldung.com/registration-verify-user-by-email 
