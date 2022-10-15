# Component diagram -- CHECK!
![component_diagram drawio (1)](https://user-images.githubusercontent.com/58511574/195619270-c165242a-2943-4c02-8124-d7c147ad5751.png)

# Sequence diagrams

# Testing plan

## Functional testing

* Sign up
  * Valid email and password provided: new user shall be created
  * Using an existing user's email: no user shall be created
  * Providing weak password: no user shall be created

* Login
  * Using and existing user's email and password: the user shall be authenticated
  * Providing an email that does not have a user associated to it: login shall fail
  * Providing wrong password to a user that is identified by an email: login shall fail

* View all CAFF files

* View CAFF file

* View purchased CAFF files

* View uploaded CAFF files

* Purchase CAFF file

* Download CAFF file

* Comment CAFF file

* Delete CAFF file

* Modify CAFF file

* Delete comment

## Security testing