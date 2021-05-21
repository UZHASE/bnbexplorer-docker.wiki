# Local Environment
The application follows a microservice oriented approach. The microservices consist of a frontend and backend application that both run in their dedicated, isolated docker container. Docker-compose is used to orchestrate the two containers and handles the following aspects:
* Source code is shared between the host and the container through a mounted volume. This way, the developer uses an IDE of her/his choice to modify the source code on the host machine.
* Network Port mapping / binding between the host and the docker container. This enables that both microservices, the frontend as well as the backend are available for the host.

# Production Environment
![](https://drive.google.com/uc?id=1clhS6VsghKnzZ9BBWfI5DeKunR6fgHOf)