# Boards

|Board|Description|
|-----|-----------|
|Client|Tickets affecting client only or both client and server.|
|Server|Tickets affecting the server only.|
|Resources|Tickets for conceptional work or documentation.|

# Labels

## Ticket types

|Label|Description|Color|Devs only|
|-----|-----------|-----|--------------|
|Story|This is a user story describing a feature request. Tickets of this type require a new Minor version.|#e5982b||
|Bug|A bug. Tickets of this type require a new Patch version.|#ee0701||
|Refactoring|Ticket of this type should be kept to a minimum - most refactoring should be done within Bug or Story tickets.|#1f797c|X|
|Task|This is a (mostly) technical task which is neither a Bug nor a Story nor a Refactoring.|#1d76db||
|Doc|This is a ticket for documentational work.|#c8f75b||
|SubTask|Developers can split stories into smaller subtasks.|#b3c7f2|X|

## Additional labels

|Label|Description|Color|Devs only|
|-----|-----------|-----|--------------|
|Epic|A grouping of related tickets.|#3E4B9E||
|Breaking Change|Ticket breaks the API & therefore requires new Major version.|#ff00ff||
|CRITICAL|High priority, e.g. for critical bugs that have to be fixed immediately in production.|#ff2f5f||
|Private|Confidential ticket. References an issue in a separate GitLab repository.|#34495E||
|DB update|This Ticket requires an update to the db (usually includes a migration script entry).|#bfdadc|X|
|Pipeline|This ticket requires a change in the deployment pipeline.|#92efeb|X|
|Config change|This ticket requires a change in the config.|#e28eb8|X|

# Pipelines

## Canban Ticket flow (deprecated)

* **New Issue -> Product Backlog**  
Grooming of the 'New Issue' Tickets by product owner and involved developers.  
Order in the Product Backlog shows the priority of a ticket and is defined by the product owner
* **New Issue -> Icebox**  
If the outcome of the grooming results in a 'nice to have' feature but unclear if it will be implemented
* **Refactoring -> In Progress**  
Entered and administrated by developers according to their needs
* **Product Backlog -> In Progress**  
Done by each Developer
* **In Progress -> Code Review**  
Done by each Developer after implementing a ticket, [our Git Workflow](https://github.com/SiLeBAT/mibi-portal-resources/wiki/Git-Workflow)
* **Code Review -> Review/QA**  
Done by each Developer after the Code Review accepts the implementation of the feature
* **Review/QA -> Done**  
Product Owner tests the implemented feature and moves the ticket to 'Done' if the feature is accepted.

# Use cases

## Discard a ticket

Write the reason in a comment and close the ticket.

## Duplicates

Close the duplicate ticket and link the remaining ticket in a comment.
