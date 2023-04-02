# API Documentation
Our project has extensive java documentation that be found in the mmss/javadoc folder, that also describes the way each controller method is RESTfully exposed. The endpoint of every method is described here, with details available under each dropdown. 

Endpoint Naming Convention: /api/classname. This lets you have one POST, PUT, GET, DELETE. If you need to make it unique, go for /api/classname/detail, where the detail is a noun, not a verb ( no actions :) ). Eg. we could have a post method at /api/appuser/moderator and api/appuser/regularuser for the appuser controller. 

Notes For Controllers: 
- Use @RequestBody for parameters that are Dtos 
- Use @RequestParam for parameters that are passed through the url, with /api/classname?parameterName=value

## Login
<details> 
<summary> <b> POST: </b> /api/login, /api/login/ </summary>

#### Description
Login an account to the Purposeful app

#### Parameters
A custom header is required for authentication with the form: "Authorization": "Base ${base64(username:password)}"

#### Return Values
A JWT token if the provided username and password matched,
401 Unauthorized otherwise.
</details>

<details> 
<summary> <b> GET: </b> /api/login, /api/login/ </summary>

#### Description
Verify that a token is valid, i.e. an user is logged in.

#### Parameters
None, only the custom header is required for authentication with the form: "Authorization": "Bearer token".

#### Return Values
An appUserDTO:
```json
{
    "id": "String",
    "email": "String",
    "password": "",
    "firstname": "String",
    "lastname": "String"
}
``` 
or 401 Unauthorized otherwise.
</details>

<details> 
<summary> <b> GET: </b> /login/employee (Example from 321) </summary>

#### Description
Login an employee

#### Parameters
```String username```  a request parameter, the username of the employee <br>
```String password```  a request parameter, the password of the employee

#### Return Values
An EmployeeDto
```json
{ 
"phoneNumber" : "String",
"userName": "String",
"personId": "int",
"communicationId": "int"
} 

```
</details>

## App User

<details> 
<summary> <b> GET: </b> /api/appuser/users</summary>

#### Description
Allows to get all users in the system

#### Return Values
```json
{
    "id": "String",
    "email": "String",
    "password": "",
    "firstname": "String",
    "lastname": "String"
}
```

#### Test:

<img width="397" alt="Screenshot 2023-02-21 at 5 41 29 PM" src="https://user-images.githubusercontent.com/72216366/220475394-156c93cd-bdd0-4df5-8032-97e4dbf9922b.png">

</details>

<details> 
<summary> <b> POST: </b> /api/appuser/regular </summary>

#### Description
Allows someone to register a new regular user account when they are not logged in

#### Parameters
```AppUserDto ```  appUserDto - the user to be registered
* ```String``` email  
* ```String``` password  
* ```String``` firstname
* ```String``` lastname

#### Return Values
```json
{
    "id": "String",
    "email": "String",
    "password": "",
    "firstname": "String",
    "lastname": "String"
}
```
</details>

<details> 
<summary> <b> POST: </b> /api/appuser/moderator</summary>

#### Description
Allows the owner to register a new moderator account

#### Parameters
```AppUserDto ```  appUserDto - the user to be registered
* ```String``` email  
* ```String``` password  
* ```String``` firstname
* ```String``` lastname

#### Return Values
```json
{
    "id": "String",
    "email": "String",
    "password": "",
    "firstname": "String",
    "lastname": "String"
}
```
</details>

<details>
<summary> <b> PUT: </b> /api/appuser/regular</summary>

#### Description
Allows the Owner, Admin and Regular users to modify the names of the given account

#### Parameters
```AppUserDto ```  appUserDto - the user to be modified
* ```String``` email
* ```String``` firstname
* ```String``` lastname

#### Return Values
```json
{
    "id": "String",
    "email": "String",
    "password": "",
    "firstname": "String",
    "lastname": "String"
}
``` 

#### Tests

Successful modification:

<img width="396" alt="Screenshot 2023-02-21 at 5 26 20 PM" src="https://user-images.githubusercontent.com/72216366/220472753-af30000c-07a6-4c29-b3f7-523a02b3ce79.png">


Test that errors are thrown correctly:

<img width="340" alt="Screenshot 2023-02-21 at 5 26 36 PM" src="https://user-images.githubusercontent.com/72216366/220472798-f84a505f-d902-43fa-8c15-2e919f6b539e.png">


</details>

<details>
<summary> <b> PUT: </b> /api/appuser/regular/password</summary>

#### Description
Allows the Owner, Admin and Regular users to modify the password of a given account

#### Parameters
```AppUserDto ```  appUserDto - the user to be modified
* ```String``` email
* ```String``` password

#### Return Values
```json
{
    "id": "String",
    "email": "String",
    "password": "",
    "firstname": "String",
    "lastname": "String"
}
``` 

#### Tests

Successful modification:

<img width="391" alt="Screenshot 2023-02-21 at 5 23 36 PM" src="https://user-images.githubusercontent.com/72216366/220472556-769e4fa7-24ba-4b7e-8789-927fbe3f1af4.png">

Test that errors are thrown correctly:

<img width="282" alt="Screenshot 2023-02-21 at 5 23 24 PM" src="https://user-images.githubusercontent.com/72216366/220472578-34753c75-75e1-4262-aecf-82f43994edb7.png">
<img width="971" alt="Screenshot 2023-02-21 at 5 25 40 PM" src="https://user-images.githubusercontent.com/72216366/220472619-67f398ef-6b5b-4d3c-a410-2d6b2d5244fd.png">
</details>

<details>
<summary> <b> PUT: </b> /api/appuser/moderator</summary>

#### Description
Allows the Owner and Admin accounts to modify the names of the given moderator account

#### Parameters
```AppUserDto ```  appUserDto - the user to be modified
* ```String``` email
* ```String``` firstname
* ```String``` lastname

#### Return Values
```json
{
    "id": "String",
    "email": "String",
    "password": "",
    "firstname": "String",
    "lastname": "String"
}
``` 

#### Tests

Successful modification:


Test that errors are thrown correctly:

<img width="299" alt="Screenshot 2023-02-21 at 5 33 22 PM" src="https://user-images.githubusercontent.com/72216366/220473906-22a2ddc7-0bde-4f59-927f-0bfd93a04f91.png">

<img width="259" alt="Screenshot 2023-02-21 at 5 34 15 PM" src="https://user-images.githubusercontent.com/72216366/220474051-d2dc3037-1516-43cc-8f88-092a99697355.png">

</details>

<details>
<summary> <b> PUT: </b> /api/appuser/moderator/password</summary>

#### Description
Allows the Owner and Admin to modify the password of a moderator account

#### Parameters
```AppUserDto ```  appUserDto - the moderator to be modified
* ```String``` email
* ```String``` password

#### Return Values
```json
{
    "id": "String",
    "email": "String",
    "password": "",
    "firstname": "String",
    "lastname": "String"
}
``` 

#### Tests

Successful modification:


Test that errors are thrown correctly:

<img width="264" alt="Screenshot 2023-02-21 at 5 39 09 PM" src="https://user-images.githubusercontent.com/72216366/220474928-64e6b0e3-6085-4f3b-a8e7-0e74a5aa5349.png">

<img width="967" alt="Screenshot 2023-02-21 at 5 39 29 PM" src="https://user-images.githubusercontent.com/72216366/220475039-7dc276bd-efd2-4cf4-aad2-30025f801ce2.png">

</details>

## Idea

<details>
<summary> <b>GET:</b> /api/idea/{id} </summary>

#### Description
Get an idea from the Purposeful App using its id

#### Parameters
`String id`: the idea's id

#### Return Value
An `IdeaDTO`
```json
{
    "id": "string",
    "isPaid": "boolean",
    "isPrivate": "boolean",
    "inProgress": "boolean",
    "title": "string",
    "purpose": "string",
    "description": "string",
    "date": "YYYY-MM-DD",
    "domains": ["domainDTOs"],
    "techs": ["techDTOs"],
    "topics": ["topicDTOs"],
    "imgUrls": ["urlDTOs"],
    "iconUrl": {"urlDTO"}
}
```

</details>

<details>
<summary> <b>GET:</b> /api/idea/user </summary>

#### Description
Get all created ideas of logged in user from the Purposeful App 

#### Parameters
N/A

#### Return Value
An ArrayList of `IdeaDTOs`
```json
[{
    "id": "string",
    "isPaid": "boolean",
    "isPrivate": "boolean",
    "inProgress": "boolean",
    "title": "string",
    "purpose": "string",
    "description": "string",
    "date": "YYYY-MM-DD",
    "domains": ["domainDTOs"],
    "techs": ["techDTOs"],
    "topics": ["topicDTOs"],
    "imgUrls": ["urlDTOs"],
    "iconUrl": {"urlDTO"}]
}
```

</details>

<details>
<summary> <b>POST:</b> /api/idea </summary>

#### Description
Returns all public criteria with the given search filters.

#### Parameters
A `SearchFilterDTO`
```json
{
    "domains": "List<String>",
    "topics": "List<String>",
    "technologies": "List<String>"
}
```

#### Return Value
An `IdeaDTO` list
```json
{
    "id": "string",
    "isPaid": "boolean",
    "isPrivate": "boolean",
    "inProgress": "boolean",
    "title": "string",
    "purpose": "string",
    "description": "string",
    "date": "YYYY-MM-DD",
    "domains": ["domainDTOs"],
    "techs": ["techDTOs"],
    "topics": ["topicDTOs"],
    "imgUrls": ["urlDTOs"],
    "iconUrl": {"urlDTO"}
}
```
</details>

<details>
<summary> <b>POST:</b> /api/idea/create </summary>

#### Description
Creates an idea in the Purposeful App

#### Parameters
An `IdeaRequestDTO`
```json
{
    "id": null,
    "isPaid": "boolean",
    "isPrivate": "boolean",
    "inProgress": "boolean",
    "date": null,
    "title": "string",
    "purpose": "string",
    "description": "string",
    "domainIds": ["domainId1","domainId2"],
    "techIds": ["techIds"],
    "topicIds": ["topicIds"],
    "imgUrls": ["urls"],
    "iconUrl": {"url"}
}
```

Here is an example of how to create an idea. Replace the Ids of the Domain Topic and Tech with the updated ones you get from the database. 

```json
{
    "id": null,
    "isPaid":true,
    "isPrivate":true,
    "inProgress":true,
    "title":"test_post",
    "purpose":"testing",
    "description":"just_a_test",
    "date":null,
    "domainIds":["bc672312-198c-47b8-839a-ba8a5ce3f745"],
    "techIds":["40b47982-a40c-4364-8915-e408bcb6b571"],
    "topicIds":["981e08dc-89b6-490f-b0e1-99bee9e9b188"],
    "imgUrls":["https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRjAo08bvUmiFOqrYCYh6VeCUQKPzkORdENovFsBGWG7A&s"],
    "iconUrl":"https://cdn.thecoolist.com/wp-content/uploads/2016/05/Japanese-Cherry-beautiful-tree.jpg"
}
```


#### Return Value
An `IdeaRequestDTO`
```json
{
    "id": "a323bdw2-sad8-mte9-n2k3-3nr920mds9d8",
    "isPaid":true,
    "isPrivate":true,
    "inProgress":true,
    "title":"test_post",
    "purpose":"testing",
    "description":"just_a_test",
    "date":null,
    "domainIds":["bc672312-198c-47b8-839a-ba8a5ce3f745"],
    "techIds":["40b47982-a40c-4364-8915-e408bcb6b571"],
    "topicIds":["981e08dc-89b6-490f-b0e1-99bee9e9b188"],
    "imgUrls":["https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRjAo08bvUmiFOqrYCYh6VeCUQKPzkORdENovFsBGWG7A&s"],
    "iconUrl":"https://cdn.thecoolist.com/wp-content/uploads/2016/05/Japanese-Cherry-beautiful-tree.jpg"
}
```

</details>

<details>
<summary> <b>PUT:</b> /api/idea/edit </summary>

#### Description
Modify an idea from the Purposeful App

#### Parameters
An `IdeaRequestDTO`
```json
{
    "id": "string",
    "isPaid": "boolean",
    "isPrivate": "boolean",
    "inProgress": "boolean",
    "title": "string",
    "purpose": "string",
    "description": "string",
    "date": "YYYY-MM-DD",
    "domains": ["domainIds"],
    "techs": ["techIds"],
    "topics": ["topicIds"],
    "imgUrls": ["urls"],
    "iconUrl": {"url"}
}
```

#### Return Value
An `IdeaRequestDTO`
```json
{
    "id": "string",
    "isPaid": "boolean",
    "isPrivate": "boolean",
    "inProgress": "boolean",
    "title": "string",
    "purpose": "string",
    "description": "string",
    "date": "YYYY-MM-DD",
    "domains": ["domainIds"],
    "techs": ["techIds"],
    "topics": ["topicIds"],
    "imgUrls": ["urls"],
    "iconUrl": {"url"}
}
```

</details>

<details>
<summary> <b> DELETE: </b> /api/idea/{id}</summary>

#### Description
Remove an idea from the Purposeful App using its id

#### Parameters
```String```  id: the idea's id

#### Return Values
A response entity with a message instance and the HttpStatus
</details>


<details>
<summary> <b> GET: </b> /api/idea/user/requests</summary>

#### Description
Get all ideas that the user provided has requested to collaborate on.

#### Return Value
List of `IdeaDTO`
```json
{
    "id": "string",
    "isPaid": "boolean",
    "isPrivate": "boolean",
    "inProgress": "boolean",
    "title": "string",
    "purpose": "string",
    "description": "string",
    "date": "YYYY-MM-DD",
    "domains": ["domainDTOs"],
    "techs": ["techDTOs"],
    "topics": ["topicDTOs"],
    "imgUrls": ["urlDTOs"],
    "iconUrl": {"urlDTO"}
}
```
</details>



## Reaction

<details> 
<summary> <b> POST: </b> /api/reaction, /api/reaction/</summary>

#### Description
React to an idea on the Purposeful App

#### Parameters
```reactionRequestDTO```  DTO of the request for a reaction to be added or removed
* ```ReactionType``` reactionType
* ```String``` idea_id
* ```String``` user_id

#### Return Values
The newly created reaction DTO
```json
{ 
"id" : null
"date" : "Date",
"reactionType": "ReactionType" ,
"idea_id": "String" ,
"user_id": "String" 
} 
```
</details>

## CollaborationResponse

<details>
<summary> <b> GET: </b> /api/collaborationResponse/{ideaId} </summary>

#### Description
Get a CollaborationResponse from the Purposeful App using the ideaId and associated user (from login)

#### Parameters
`String ideaId`: the id of the idea associated with the response

#### Return Value
A `CollaborationResponseDTO`
```json
{
    "id": "string",
    "message": "string",
    "additionalContact": "string"
}
```
</details>

<details> 
<summary> <b> POST: </b> /api/collaborationResponse/approve </summary>

#### Description
Approves a collaboration request

#### Parameters
A `collaborationResponseInformationDTO`. 

```json
{ 
    "collaborationRequestId": "string",
    "message": "string",
    "additionalContact": "string"
} 
```


#### Return Value
A `CollaborationResponseDTO`
```json
{ 
    "id": "string",
    "message": "string",
    "additionalContact": "string"
} 
```

</details>

<details> 
<summary> <b> POST: </b> /api/collaborationResponse/decline </summary>

#### Description
Declines a collaboration request

#### Parameters
A `CollaborationResponseDTO`
```json
{ 
    "id": "string",
    "message": "string",

} 
```
#### Return Value
A `CollaborationResponseDTO`
```json
{ 
    "id": "string",
    "message": "string",
    "additionalContact": "string"
} 
```

</details>  


## CollaborationRequest

<details> 
<summary> <b> POST: </b> /api/collaborationRequest </summary>

#### Description
Sends a collaboration request

#### Parameters
```collaborationRequestDTO```  The DTO containing the idea, the message, and the additional contact information

```json
{ 
"ideaId" : "String",
"message": "String" ,
"additionalContact": "String" 
} 
```

#### Return Values
A `CollaborationRequestDTO`
```json
{
    "id": "String",
    "ideaId": "String",
    "message": "String",
    "additionalContact": "String",
    "hasResponse": "boolean"
}
```
</details>

## Domain

<details>
<summary> <b> DTO </b> </summary>

#### JSON

```json
{
    "id": "uuid",
    "name": "string"
}
```
</details>

## Technology

<details>
<summary> <b> DTO </b> </summary>

#### JSON

```json
{
    "id": "uuid",
    "name": "string"
}
```
</details>

## Topic

<details>
<summary> <b> DTO </b> </summary>

#### JSON

```json
{
    "id": "uuid",
    "name": "string"
}
```
</details>

## URL

<details>
<summary> <b> DTO </b> </summary>

#### JSON

```json
{
    "id": "uuid",
    "url": "string",
    "presetIcon": "boolean"
}
```
</details>

## Class Name

<details> 
<summary> <b> GET/POST/PUT/DELETE: </b> /pathToEndpoint </summary>

#### Description
Description of what endpoint does

#### Parameters
```type parameter```  description of parameter

#### Return Values
```json
{ 
"id": "String",
"message": "String",
"additionalContact": "String",
"status": "Status" 
} 
```
</details>