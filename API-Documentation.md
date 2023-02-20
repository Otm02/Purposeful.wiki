# API Documentation
Our project has extensive java documentation that be found in the mmss/javadoc folder, that also describes the way each controller method is RESTfully exposed. The endpoint of every method is described here, with details available under each dropdown. 

Endpoint Naming Convention: /api/classname. This lets you have one POST, PUT, GET, DELETE. If you need to make it unique, go for /api/classname/detail, where the detail is a noun, not a verb ( no actions :) ). Eg. we could have a post method at /api/appuser/moderator and api/appuser/regularuser for the appuser controller. 

Notes For Controllers: 
- Use @RequestBody for parameters that are Dtos 
- Use @RequestParam for parameters that are passed through the url, with /api/classname?parameterName=value

## Login
<details> 
<summary> <b> POST: </b> /login, /login/ </summary>

#### Description
Login an account to the Purposeful app

#### Parameters
A custom header is required for authentication with the form: "Notifiaction": "Base ${base64(username:password)}"

#### Return Values
A JWT token if the provided username and password matched,
401 Unauthorized otherwise.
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

## Class Name

<details> 
<summary> <b> GET/POST/PUT/DELETE: </b> /pathToEndpoint </summary>

#### Description
Description of what endpoint does

#### Parameters
```type parameter```  description of parameter

#### Return Values
The type the object returns. If its a DTO, specify its feild in json format as below
```json
{ 
"feildname" : "type",
"secondFeildname": "type" 
} 
```
</details>