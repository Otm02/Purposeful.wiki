# API Documentation
Our project has extensive java documentation that be found in the mmss/javadoc folder, that also describes the way each controller method is RESTfully exposed. The endpoint of every method is described here, with details available under each dropdown. 

## Login

<details> 
<summary> <b> GET: </b> /login </summary>

#### Description
Login a visitor

#### Parameters
```String username```  a request parameter, the username of the visitor <br>
```String password```  a request parameter, the password of the visitor

#### Return Values
A VisitorDto
```json
{ 
"balance" : "double",
"userName": "String",
"personId": "int",
"communicationId": "int"
} 

```
</details>

<details> 
<summary> <b> GET: </b> /login/employee </summary>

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

## Loan

<details> 
<summary> <b> GET: </b> /loan/{id} </summary>

#### Description
Gets a loan given its id

#### Parameters
```int id```  a path variable, the id of the Loan

#### Return Values
A LoanDto
```json
{ 
"exchangeId" : "int",
"dueDate": "Date", 
"submittedDate" : "Date", 
"exchangeStatus" : "ExchangeStatus", 
"visitorId" : "string", 
"artefactId" : "int"
} 
```
</details>