# Welcome to the CardBouncer wiki!

The application will present to the user a form to fill in, represented by the class *ApplicantDetails*. When the form is submitted the search will produce a result represented by the *Card* class and the search will be saved as a *SearchResult* class for logging/investigation purposes.
The UML class diagram is as follows:

![Class Diagram image.](./images/ClassDiagram.png "Class diagram")

The entities are connected via simple association relationships.

## Architecture

A controller called "SearchController" has been added to host the actions for collecting the data being submitted and retrieving the cards.
The controller is being injected the data repository as a dependency in order to have a better separation of concerns and allow mocking in the unit tests.
Async action also allow the app pool on the web-server to free up threads for new requests.
The use of a Guid as parameter type for the get action "Selection" is to avoid the caller guessing ids and compromising privacy.

## Running the solution

The solution uses an in-memory database therefore is ready to be run.