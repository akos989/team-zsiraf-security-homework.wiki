# Functional testing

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
    * They have enough balance: they shall receive ownership over the CAFF file and the price shall be transferred from them to the creator
    * They do not have enough balance: no changes shall be made
  * Unauthenticated user tries to do this: no changes shall be made

* Download CAFF file
  * Authenticated user tries to do this:
    * They have ownership over the CAFF file: they shall be able to download the CAFF file
    * They do no have ownnership over the CAFF file: they shall not be able to download the CAFF file
  * Unauthenticated user tries to do this: they shall not be able to download the CAFF file

* Comment CAFF file
  * Authenticated user tries to do this:
    * They have ownership over the CAFF file: new comment shall be created and associated to the CAFF file
    * They do no have ownnership over the CAFF file: no comment shall be created
  * Unauthenticated user tries to do this: no comment shall be created

* Delete CAFF file
  * Authenticated user tries to do this:
    * User is admin: the CAFF file shall be deleted
    * User is the creator of the CAFF file: the CAFF file shall be deleted
    * User is not admin and is not the creator of the CAFF file: the CAFF file shall not be deleted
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

# Security testing
* Frontend
  - We plan to develop the frontend of the application in Angular. With Angular we will use the official coding style guide which is listed on this page: <https://angular.io/guide/styleguide>.
* Backend
  - The main backend of the application will be written in .NET Core with Microsoft's official coding conventions: <https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions>.

&emsp;&emsp; To keep the above mentioned Angular and C# standards we will integrate SonarLint as a plugin into the IDEs used for development.

* Native component
  - For the static analysis of the C++ component we will use SonarCloud, which helps to find bugs and vulnerabilities.
  - For dynamic testing purposes we will use Deleaker.
