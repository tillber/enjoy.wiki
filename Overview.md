# Overview - Layer/File Descriptions
The application is built from an MVC structure which means that the application contains three main layers.
* **Model** (Where the logic happens)
* **View** (Handles the different views upon requests)
* **Controller** (Handles the "flow" of the requests, methods and the contact between the different layers)

Some additional layers such as **Integration**, which handles the database integration, is also present. Here is a quick run down on the existing layers and containing files in this repo.

## Main
* **Application.java** Here is the main method - where you can start and run your application locally.
* **LoginSuccessHandler.java** Handles the authentication of users and the different pages allowed to view.
* **SecurityConfiguration.java** Here you can add and customize Spring's security, such as authorizing different GET/POST requests or implementing password encryption for users

## Model
The majority of these files are entities - classes which translate the table from the database. Here you can adjust and change the annotations and parameters to fit your implementation of your database.
* **Application.java** An entity for the application form. 
* **Availability.java** Entity for the availability which is part of the application form.
* **Competence.java** Entity which describes the type of competence a user has, also part of the application form.
* **Experience.java** Entity where the user specifies its area of expertise. This is also part of the application form.
* **MyUserDetails.java** This class is not an entity but is needed in order for the Spring Security to be able to implements its authorization on users. It extends the UserDetails interface which is part of the Spring middleware.
* **NonUnderAged.java** Custom annotation class which is part of the validation of the users date of birth (see Users.java). Here we define and add the new annotation, link it to the appropriate class that handles the actual validation.
* **Role.java** An entity representing the different roles a user can have, linked to the user.
* **Status.java** Entity describing the status an application can have.
* **UnderagedValidator.java** Here is where the actual validation is done for the @NonUnderAged annotation.
* **User.java** A user entity. Just like any other entity.
* **UserAlreadyExistsException.java** Custom exception for when a user is already registered with a given email, username.

## View
* **RequestDispatcher.java** Here is where you managed the requests to different views/pages such as /register or /login and where to direct the user after requests. There is also possibility to add constraints such as allowing certain pages to be view only if the user has a special authority as explained earlier.

## Controller
* **ApplicationService.java** A controller designed for handling the application forms (create/save).
* **UserService.java** A separate controller for handling users: load users & register new user.

## Integration
This layer consists mostly of interfaces which is needed in order for us to integrate JPA instead of using raw SQL-queries. Basically, here is where the actual database requests are defined. Every **.java** class that ends with Repository falls under this category. Basically, when you need to retrieve certain data from your database tables - a repository class must be defined and extend the JpaRepository interface.

## Resources
Here is where you add your HTML/CSS/JS files. Don't be confused over how the HTML looks - that is the Thymeleaf framework dialect that is used. Read more about the dialect [here](https://www.thymeleaf.org/doc/articles/sayhelloextendingthymeleaf5minutes.html).

## Testing (Bonus)
Here is where you can add your test files and test your application.
* **LinksAndRedirectsTest.java** Test if the application redirects as expected and is authorizing correctly.
* **LoginTests.java** Tests if an existing user with different level of authorization can connect and log in to the application.
* **RegisterFormTest.java** Tests the registration form for different inputs and expected errors/validations.
* **UserTests.java** Tests to add a number of users to a mock database and verify their existence.