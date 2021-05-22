We created several Git repositories for this project and decided that each microservice is versioned in its own repository. We saw several advantages with this strategy. It forced us to completely decouple the microservices as the communication between them was only possible over a standardized protocol such as HTTP or an asynchronous messaging system. Another aspect was the easier deployability of the application.

4 repos:
- frontend
- backend
- docker
- documenation