We created several Git repositories for this project and decided that each microservice is versioned in its own repository. We saw several advantages in this strategy. It forced us to completely decouple the microservices as the communication between them was only possible over a standardized protocol such as HTTP or an asynchronous messaging system. Another aspect was easier deployability of each microservice. As the git repository always was the starting point of our CI/CD pipelines, it was easier to deploy each microservice on its own.

The application structure is as follows in terms of git repositories:
* frontend (microservice)
* backend (microservice)
* docker (Docker-compose for local development)
* documenation (GitHub Page to host documentation