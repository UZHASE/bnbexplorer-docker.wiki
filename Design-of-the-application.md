The structure of the application in terms of microservices.

# General (Julius)
The application follows a microservice oriented approach. The microservices consist of a frontend and backend application that both run in their dedicated, isolated docker container. The communication between the two microservices is based on HTTP requests. The role of the frontend microservice is to expose a web UI to the end user. The frontend handles the user's interaction with the application. On the other hand, the backend microservice is responsible for implementing the business logic of the application and to expose the data.

# Frontend

The frontend microservice was built as a ReactJS application, a popular JS framework to build web applications. 
Due to the limited scope of our application, we designed it as a single page app, also to give its users a full overview of its functionality upon opening the service. 
Given that decision, the main focus was to a) build small components, and b) rely on usability.
For that reason we made use of React's lightweight function components and used React Hooks to add state or logic where needed.
Moreover, this enabled us to not rely on additional state management libraries, such as Redux, which would, given the limited scope of the application, make the application's design too verbose. Therefore, we used the classic top-down data flow of React.

The components that we implemented were designed to be reusable, meaning that they were written to be as generic as possible and thus, e.g. the filter components could be reused for other applications as well and not just within the context of filter airbnb listings.

As for the styling, we mostly relied on Material-UI to build our visual components, and thus, only minor styling changes were needed. Nevertheless, we decided to use dedicated stylesheets and only relied on inline-styling to a minor degree, which benefits the readability of the code greatly.

We decided to factor out major business-logic functions out of the components into dedicated services, to keep the components more readable, while greatly increasing the testability of these methods, since they are now implemented as reusable standalone functions.

Furthermore, we designed our filter components to include "debouncing" of value changes, since adjusting the filtering of the listings results in an API call to the backend. To avoid spamming the backend, API calls only occur once a certain amount of time after the last change has passed.

Since this project asked for a visual approach, a map of New York and the airbnb listing locations need to be shown. We decided to use a library which integrated many Google Maps functionalities into a React-friendly component. Nonetheless, this library lacked support for multiple heatmaps, and we decided to extend the library to facilitate this particular need.

# Backend (Cristian)