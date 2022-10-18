# Use-Case
![image](https://user-images.githubusercontent.com/61427905/195450609-e86384ca-0a01-4f1a-8e3f-25bbaf230f60.png)
<p align="center">1. Use case diagram</p>

# Functional Requirements
| ID | Description | Use-case |
| ------------- | ------------- | ------------- |
| R1 | Users can register to the webshop | Sign up |
| R2 | Uses can log in the webshop | Log in |
| R3 | Administrators can log in the webshop | Log in |
| R4 | Only logged in users can view or modify contents of the application | Log in |
| R5 | Users can see all the uploaded CAFF files | View all CAFF files |
| R6 | Users can search CAFF files based on their names | View all CAFF files |
| R7 | On the webpage CAFF files are shown as GIFs | View all CAFF files |
| R8 | When clicking on a CAFF file a detail view is shown | View all CAFF files, View neutral CAFF file |
| R9 | On the detailed view users can purchase CAFF files | View all CAFF files, View neutral CAFF file, Purchase CAFF file |
| R10 | On the detailed view users can download purchased CAFF files | View all CAFF files, View neutral CAFF file, Download CAFF file |
| R11 | On the detailed view users can write comments on CAFF files | View all CAFF files, View neutral CAFF file, Comment CAFF file |
| R12 | Users can view their purchased CAFF files | View purchased CAFF files |
| R13 | Clicking on a purchased CAFF file a detailed view is shown | View purchased CAFF files, View purchased CAFF file |
| R14 | On the detailed view of purchased CAFF files users can download CAFF files | View all CAFF files, View purchased CAFF file, Download CAFF file |
| R15 | On the detailed view of purchased CAFF files users can write comments | View all CAFF files, View purchased CAFF file, Comment CAFF file |
| R16 | Users can view their own uploaded CAFF files | View uploaded CAFF files |
| R17 | Clicking on an uploaded CAFF file a detailed view is shown | View uploaded CAFF files, View uploaded CAFF file |
| R18 | On the uploaded CAFF file's detailed view users can download CAFF file | View uploaded CAFF files, View uploaded CAFF file, Download CAFF file |
| R19 | On the uploaded CAFF file's detailed view users can comment CAFF file | View uploaded CAFF files, View uploaded CAFF file, Comment CAFF file |
| R20 | On the uploaded CAFF file's detailed view users can delete the CAFF file | View uploaded CAFF files, View uploaded CAFF file, Delete CAFF file |
| R21 | Administrators can delete anyone's uploaded CAFF files | View all CAFF files, View CAFF file, Delete CAFF file |
| R22 | Administrators can modify anyone's uploaded CAFF files | View all CAFF files, View CAFF file, Modify CAFF file |
| R23 | Administrators can delete anyone's comments written on CAFF files | View all CAFF files, View CAFF file, Delete comment |

# Security Requirements
## Confidentiality
- The list of a user's purchased CAFF files can only be viewed by the same user.
- The list of a user's uploaded CAFF files can only be viewed by the same user.
- Users can only view their own user data.
## Integrity
![image](https://user-images.githubusercontent.com/61427905/195450711-27cae5d9-5a1c-4a85-bc3a-67ee2951b217.png)
<p align="center">2. System boundaries</p>

- Only administrators are allowed to modify uploaded CAFF files.
- Only administrators are allowed to delete any uploaded CAFF file.
- Only administrators are allowed to delete comments on CAFF files.
- Users can only download CAFF files that they have already purchased.
- Users can only delete their own uploaded CAFF files.
- Users can only purchase CAFF files that they haven't already purchased.
- Users cannot purchase their own uploaded CAFF files.
- Anyone can comment and view other comments on any CAFF file.
- Users can only upload CAFF files that consist of legal CIFF files.
## Availability
- Users and administrators can interact with the webshop anytime.
## Authentication
- Only logged in users can interact with the webshop.
- Users shall create their own profiles.
## Authorization
- Deletion and modification of CAFF files are based on roles.
## Auditing
- Interactions with CAFF files are logged.

# Threat assessment
## Assets
### Physical
- Servers
- Physical computers that run the software
- Network components
### Human
- Users
### Logical
- Web server
- User data handler
- CAFF file handler
- CAFF file parser
- Payment component
- Authentication component
- User data
- CAFF files
![image](https://user-images.githubusercontent.com/61427905/196484706-c9e40373-caa1-49c0-90ba-ef0ab23db8ec.png)
<p align="center">3. System data flow</p>

## Threats
### Spoofing
| ID | Description |
| ------------- | ------------- |
| T1 | Users try to download CAFF files that they haven't purchased |
| T2 | Users try to delete other user's CAFF files |
| T3 | User try to upload CAFF files as another user |
| T4 | Admins try to download CAFF files |
### Tampering
| ID | Description |
| ------------- | ------------- |
| T5 | Changing the access rights of users |
| T6 | Faking unsuccessful authentication to look like it was successful |
| T7 | Trying to upload CAFF files with an illegal format |
| T8 | Intercepting HTTP responses from the server and replacing CAFF files with different ones |
### Repudiation
| ID | Description |
| ------------- | ------------- |
| T9 | Trying to alter logs |
### Information disclosure
| ID | Description |
| ------------- | ------------- |
| T10 | Intercepting HTTP requests or responses with CAFF file data in them and publish these on other websites |
### Denial of Service
| ID | Description |
| ------------- | ------------- |
| T11 | Buffer overflow attacks: send more traffic to the server than it was build to withstand |
### Elevation of Privilege
| ID | Description |
| ------------- | ------------- |
| T12 | Simple user tries to authenticate as administrator |

## Threat Countermeasures
### Authentication
Related threats: T2, T3, T12
- Users have to log in to the webshop using email address and password
- To protect passwords in case of data leaks passwords are stored int a hashed and salted way
- Password policy is in place to require the users to use more difficult passwords

### Authorization
Related threats: T5, T12
- Roles in the system: simple user, admin
- Authorization system works together with authentication which limits the usage rights for the different roles

### HTTPS communication
Related threats: T8, T10
- Communication happens over HTTPS to encrypt data

### CAFF files protection
Related threats: T1, T4, T7
- Web server doesn't receive CAFF files until the user purchased them
- Backend server has a module which checks the integrity and legality of the uploaded CAFF and CIFF files

### Logging policy
Related threats: T9
- Server logs are stored internally
- Logs are not visible to any user not even admins
- Logs are only visible to the maintenance team of the system

### Countermeasures agains DoS attacks
Related threats: T11
- An ideal solution would be to enable a cloud based DoS protection service
- Load balancer

These countermeasures are harder to implement so they will not be enabled in the application