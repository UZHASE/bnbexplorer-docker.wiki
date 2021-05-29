# Local Environment
The application follows a microservice oriented approach. The microservices consist of a frontend and backend application that both run in their dedicated, isolated docker container. Docker-compose is used to orchestrate the two containers and handles the following aspects:
* Source code is shared between the host and the container through a mounted volume. This way, the developer uses an IDE of her/his choice to modify the source code on the host machine.
* Network Port mapping / binding between the host and the docker container. This enables that both microservices, the frontend as well as the backend are available through a predefined port on the host machine. E.g. The frontend is bound to port 3000 and accessible on the host via [http://localhost:3000](http://localhost:3000)

# Production Environment
There exists a CI/CD pipeline for both the frontend / backend which both include the following steps:
* On Pull Request opened, Travis CI pulls the branch from GitHub
* Travis CI builds the project
* Travis CI runs the automated tests
* Test results are visible in GitHub Pull Request
* Sonarcloud runs static code analysis and decorates the Pull Request with an overview of the achieved code quality
* On merge commit to main, Travis CI initiates deploy to Heroku

To implement a CI/CD pipeline, we used GitHub as our starting point. Since we use it already for version control and due to its great support for various service integrations, our choice was easy. Since one of our team members was already experienced with Travis CI and it provides all the features we needed, Travis CI was chosen as the build server.


For the production environment, Heroku was chosen due to it's free tier plan. To keep the development and production environment as close as possible, the production servers were provisioned based on the Dockerfiles used for the local development. To reflect the microservice structure mentioned above, two Heroku instances were configured. One for the frontend, and one for the backend.


![](https://drive.google.com/uc?id=1clhS6VsghKnzZ9BBWfI5DeKunR6fgHOf)