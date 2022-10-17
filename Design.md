# Component diagram -- CHECK!
![component_diagram drawio (1)](https://user-images.githubusercontent.com/58511574/195619270-c165242a-2943-4c02-8124-d7c147ad5751.png)

# Sequence diagrams // TODO
### Register
![sequence_diagrams-Register drawio](https://user-images.githubusercontent.com/58511574/196053747-d9ad4e65-ed53-4845-8407-974f475d1d28.png)

### Login
![sequence_diagrams-Login drawio](https://user-images.githubusercontent.com/58511574/196054272-22a18370-cfab-4363-8a9b-ddd420d97971.png)

### File upload
![kép](https://user-images.githubusercontent.com/61523837/196108054-177d3c5c-cfd5-4a19-993d-36f98531a843.png)

### File open
![kép](https://user-images.githubusercontent.com/61523837/196109448-d7a5a186-99b9-414d-9341-caba0d14531e.png)


### File edit
![kép](https://user-images.githubusercontent.com/61523837/196108105-05ed6712-f4a4-46ef-b30d-4967e1d4633c.png)


### File delete
![kép](https://user-images.githubusercontent.com/61523837/196108144-a1a8600f-84de-421f-bc7e-a1df18809588.png)


### Comment on file
![kép](https://user-images.githubusercontent.com/61523837/196108175-9f576b8e-73da-4404-b17e-c1da378fed2b.png)


### Delete comment on file
![kép](https://user-images.githubusercontent.com/61523837/196108196-d9902313-f9c0-433e-bcc7-feeb421d12f9.png)

### Purchase file
![sequence_diagrams-File purchase drawio (1)](https://user-images.githubusercontent.com/58511574/196243013-c0a4529e-bc6d-4006-83bd-5227f48c88d5.png)


### Download file
![sequence_diagrams-File download drawio](https://user-images.githubusercontent.com/58511574/196244586-1a8ac3e3-def3-4254-97b4-6f30d274eaa9.png)


# Testing plan

## Functional testing

* Sign up
  * Valid email and password provided: new user shall be created
  * Using an existing user's email: no user shall be created
  * Providing weak password: no user shall be created

* Login
  * Using an existing user's email and password: the user shall be authenticated
  * Providing an email that does not have a user associated to it: login shall fail
  * Providing wrong password to a user that is identified by an email: login shall fail

* View all CAFF files
  * Authenticated user tries to do this: they shall receive the list of all CAFF files to see
  * Unauthenticated user tries to do this: they shall not receive any CAFF files to see

* View CAFF file
  * Authenticated user tries to do this: they shall receive the CAFF file to see
  * Unauthenticated user tries to do this: they shall not receive any CAFF files to see

* View purchased CAFF files
  * Authenticated user tries to do this: they shall receive their list of purchased CAFF files to see
  * Unauthenticated user tries to do this: they shall not receive any CAFF files to see

* View uploaded CAFF files
  * Authenticated user tries to do this: they shall receive their list of uploaded CAFF files to see
  * Unauthenticated user tries to do this: they shall not receive any CAFF files to see

* Purchase CAFF file
  * Authenticated user tries to do this:
    * They have enough balance: they shall be the new owner of the CAFF file and the price shall be transferred from them to the previous owner
    * They do not have enough balance: no changes shall be made
  * Unauthenticated user tries to do this: no changes shall be made

* Download CAFF file
  * Authenticated user tries to do this:
    * They own the CAFF file: they shall be able to download the CAFF file
    * They do no own the CAFF file: they shall not be able to download the CAFF file
  * Unauthenticated user tries to do this: they shall not be able to download the CAFF file

* Comment CAFF file
  * Authenticated user tries to do this: new comment shall be created and associated to the CAFF file
  * Unauthenticated user tries to do this: no comment shall be created

* Delete CAFF file
  * Authenticated user tries to do this:
    * User is admin: the CAFF file shall be deleted
    * User owns the CAFF file: the CAFF file shall be deleted
    * User is not admin and does not own the CAFF file: the CAFF file shall not be deleted
  * Unauthenticated user tries to do this: the CAFF file shall not be deleted

* Modify CAFF file
  * Authenticated user tries to do this:
    * User is admin: the CAFF file shall be modified
    * User is not admin: the CAFF file shall not be modified
  * Unauthenticated user tries to do this: the CAFF file shall not be modified

* Delete comment
  * Authenticated user tries to do this:
    * User is admin: the comment shall be deleted
    * User is not admin: the comment shall not be deleted
  * Unauthenticated user tries to do this: the comment shall not be deleted

## Security testing // TODO

* Frontend testing

* Backend testing

* Native component testing