### Issues Related to the Practice Application
* [#133](https://github.com/bounswe/bounswe2023group8/issues/133): Outlined the features I intend to incorporate, including their corresponding user interfaces, API endpoints, data models, and the step-by-step process to accomplish my overall objective.

* [#173](https://github.com/bounswe/bounswe2023group8/issues/173): Issue for writing individual contribution report.

### API Utilization:
- Utilized Third-Party URIs:
  - Asterank API: Used to fetch information about asteroids and planets. The API provides search functionality and data retrieval for the application.
- Created API Functions:
  - `useAsterankSearchQuery`: Handles the search functionality for asteroids and planets using the Asterank API.
  - `useSaveAsteroidMutation`: Handles the saving of asteroids by making appropriate API requests.
  - `useSavedAsteroidsQuery`: Retrieves the list of saved asteroids from the API.
  - `useSavePlanetFactMutation`: Handles the saving of planet facts by making API requests.
  - `useSavedPlanetFactsQuery`: Retrieves the list of saved planet facts from the API.
### Sample API Calls:
- Example Search Request:
  - Request: GET /api/asterank/search?term=asteroid
  - Response:
	- Status Code: 200 OK
	- Body: JSON response containing search results for the term "asteroid"
- Example Save Asteroid Request:
  - Request: POST /api/asterank/save
  - Body: JSON payload containing the details of the asteroid to be saved
  - Response:
	- Status Code: 201 Created
	- Body: JSON response confirming the successful saving of the asteroid

### Challenges:
- One of the main challenges encountered during the implementation was handling asynchronous data fetching and updating the UI accordingly. The team had to carefully manage the state and ensure proper handling of loading states and error cases.
