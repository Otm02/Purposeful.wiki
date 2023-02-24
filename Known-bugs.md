## User Story ID036
As a user, I want to see all the conversations around ideas for which I have expressed interest, so that conversations are organized around it and I can easily continue them.

**Known Bugs**
* When requesting to delete an idea, users can currently delete any idea given they have the UUID of the specific idea even if it doesn't belong to them.

## User Story ID016
As a user, I want to be able to modify the details of any idea that I have posted it so that my idea can be changed over time 

**Known Bugs**
* When requesting to modify an idea, users can currently modify any idea given they have the UUID of the specific idea even if it doesn't belong to them.

## Task T003
Design and implement the domain model

**Known Bugs**
* The association between `AppUser` and `Role` (`RegularUser`/`Moderator`/`Owner`) is currently bidirectional, but the direction from `AppUser` to `Role` is not maintained and we shouldn't have bidirectional associations. So we should remove that direction and keep the direction from `Role` to `Appuser` (`OneToMany`).
* After making it unidirectional, we need to add the tag `@OnDelete` to the `OneToMany` to ensure that when an app user is deleted, its role is also deleted.

## Task T032
Create the necessary DTO objects to create a new user account

**Known Bugs**
* It is not really a bug and it is currently working. However, it would be cleaner to move the method `convertToDto` from the util class to the DTO class and make it static. 
