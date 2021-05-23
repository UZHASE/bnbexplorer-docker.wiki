The structure of the application in terms of microservices.

# General (Julius)
The application follows a microservice oriented approach. The microservices consist of a frontend and backend application that both run in their dedicated, isolated docker container. The communication between the two microservices is based on HTTP requests. The role of the frontend microservice is to expose a web UI to the end user. The frontend handles the user's interaction with the application. On the other hand, the backend microservice is responsible for implementing the business logic of the application and to expose the data.

# Frontend (Fabian, Pascal)
- services, easier for testing, independent
- google-map-react library extend for multiple heatmaps
- debouncing

The frontend microservice was built as a ReactJS application, a popular JS framework to build web applications. 
Due to the limited scope of our application, we designed it as a single page app, also to give its users a full overview of its functionality upon opening the service. 
Given that decision, the main focus was to a) build small components, and b) rely on usability.
For that reason we made use of React's lightweight function components and used React Hooks to add state or logic where needed.
Moreover, this enabled us to not rely on additional state management libraries, such as Redux, which would, given the limited scope of the application, make the application's design too verbose. Therefore, we used the classic top-down data flow of React.

The components were designed to be reusable, meaning that they were written to be as generic as possible and thus, e.g. the filter components could be reused for other applications as well and not just within the context of filter airbnb listings.

As for the styling, we mostly relied on Material-UI to build our visual components, and thus, only minor styling changes were needed, which we decided to do by using React's inline-styling. However, dedicated stylesheets were used where major style changes were needed.



# Backend (Cristian)