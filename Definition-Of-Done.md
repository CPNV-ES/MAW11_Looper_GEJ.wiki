# Definition of Done - Looper

## Project constraints
* The project respects the technical constraint : No JavaScript, only PHP, HTML and CSS.
* The use of basic libraries is authorized, but frameworks are prohibited.

## Code quality
* The code adheres to PSR12 naming conventions.
* The code is written in an object-oriented manner.
* The established project directory structure is followed consistently.
* All business logic is separated from the user interface.
* The code includes appropriate error handling to ensure robustness.
* The code is modular and promotes reusability, with minimal amount of logic duplication.

## Testing
* All tests related to a story must pass successfully.
* Integration between system components (e.g., database interactions and API endpoints) is verified and functioning correctly.

## Global Features

* All pages must include the ability to navigate back to the main page by clicking the application logo in the header.

## Documentation
* Database documentation is continuously maintained and kept up-to-date.
* All API routes are documented comprehensively.

## Security
* The back-end does not permit operations that the front-end is not designed for (e.g., editing an exercise outside of its designated phase).
* The application is tested for SQL injections.
* Sensitive configurations, such as API keys or credentials, are stored securely as environment variables, not hardcoded in the project or exposed in repositories like GitHub.

## Deployment
* Deployment is tested on the production Docker stack prior to any release to ensure a smooth and reliable release process.

## Approval
* All merged code on the development branch is reviewed by at least one team member.
* Reviewer assignments are rotated to ensure diverse perspectives and reduce potential oversights.
* All libraries used in the project must receive client approval before implementation.

## Database
* PostgreSQL best practices must be respected, including proper indexing, normalization, and efficient query structuring.
* Primary keys (PK) should be defined as serial to ensure unique identification of records.
