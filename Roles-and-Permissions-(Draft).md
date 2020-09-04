## Users
The MiBi System supports two broad user types:
1. Special Users
2. Institute Users

The Special users can have one of two specific roles: Super User or Anonymous.  All other Users are considered Institute Users.  These users belong to a specific institute and are assigned one of the Institute User Roles

## The MiBi Roles
### Super User
An administrator of the MiBi Site. The super user needs to be able to define the institute super user for each institution and to edit institutional and user data.

### Anonymous
An anonymous visitor of the MiBi site who uses the available services without identifying herself to the system through the MiBi login.

### Institute Super User
An institute administrator responsible for user management at a given institution.

### Privileged User
A user who can see and operate on his own data and the data of the institute the user is assigned to. 

### User
A user who can see and operate on his own data.

## Table of Roles and Permissions
| Operation | Anon | Super User | Institute Super User | Privileged User | User |
| -- | -- | -- | -- | -- | -- |
| Promote/Demote to/from Institute Super User |  | :heavy_check_mark: |  |  |  |
| Promote/Demote to/from  Privileged User |  | :heavy_check_mark: | :heavy_check_mark: |  |  |
| Add as User |  | :heavy_check_mark: |  :heavy_check_mark: |  |  |
| Validate Dataset | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| Send Dataset to BfR | | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |  
| Operate on own Dataset | | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |  
| Operate on institute Dataset | | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |  |  
| View Results of own Dataset | | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |  
| View Results of institute Dataset | | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |  |  
| Edit own profile| | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |  
| Edit Institute profile| | :heavy_check_mark: | :heavy_check_mark: |  |  |  


### Fields for users:

name; email (=login); phone number; institution; access rights; password

### Fields for institution:

postal address; institutional phone number;
