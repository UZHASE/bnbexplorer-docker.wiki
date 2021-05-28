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

# Backend
The backend of this application is powered by Python using [Connexion](https://github.com/zalando/connexion), which is a framework (built on top of [Flask](https://flask.palletsprojects.com/en/2.0.x/)) to conveniently build web-applications based on a given OpenAPI specification. Such a lightweight framework suits our project's needs perfectly, because we do not need all the added complexity that comes with other large-scale frameworks such as e.g., Django. Another added benefit of using Connexion is that we were able to start our development process by defining an OpenAPI specification (via [Swagger Editor](https://editor.swagger.io/)) and from there, use [Swagger Codegen](https://github.com/swagger-api/swagger-codegen) to autogenerate our backend template. That way, our model and controller classes were automatically generated and we could quickly start with the implementation of the persistance layer and business logic. Last but not least, by providing an OpenAPI specification Connexion validates requests and endpoint parameters automatically.  We chose to implement the backend application in Python, since we all knew Python already mainly from AI/ML classes, but had no specific knowledge on developing microservices with Python. Therefore, we wanted to learn something new for this project. Another reason in favour of this decision is that by using Python, we were quite flexible to use any ML libraries without much overhead in case we wanted to.

## Datasources  
  
- [NYC AirBnB Open Data](https://www.kaggle.com/dgomonov/new-york-city-airbnb-open-data): The initial dataset of AirBnB NYC AirBnB listings of 2019.  
- [NYC Police Crime Data](https://www.kaggle.com/mrmorj/new-york-city-police-crime-data-historic): Reported crimes in NYC.  
- [NYC Rat sightings](https://www.kaggle.com/new-york-city/nyc-rat-sightings): An overview of rat sightings in NYC.  
- [AirBnB Reviews](http://insideairbnb.com/get-the-data.html): Review dataset for (NYC) AirBnB listings  
- [NYC AirBnB Listing Images](https://github.com/UZHASE/bnbexplorer-backend/tree/main/scripts/image_scraper): Based on the given listing IDs, we scraped their images from the official AirBnB website. Click on the link to get to the folder containing the dataset and the used scripts to obtain the images. We then enhanced the initial dataset with the scraped images.  
  
## Design Overview  
We structured our application in the following packages, following the typical microservice architecture:  
  
- **Models:** Autogenerated model classes in accordance to our OpenAPI specification.  
- **Repositories:** Persistance layer, which handles database access and thus connects our application to the datasets.  
- **Controllers:** Autogenerated controllers exposing data through REST endpoints. By using the Connexion framework, the controllers validate requests and the provided parameters according to our OpenAPI specification. Additionally, it exposes our [Swagger UI](https://bnbexplorer-backend.herokuapp.com/api/v1/airbnb-explorer/ui/), which provides a convenient interface to try out our API without having to manually craft REST requests.  
- **Utils:** Comprises global utility classes and methods.  
- **Dbutils:** Custom PyPika (SQL) functions.  
- **Swagger:** Directory to host our OpenAPI  
  
To keep our microservice as lightweight as possible, we used [SQLite](https://www.sqlite.org/index.html) to manage our data. The main reason for it being that, since we do not need to handle any user data/input and are thus limited to read-only access, we did not want to introduce a heawyweight ORM system. SQLite thus provides a lightweight and file-based solution that suits our requirements. Additionally, since we provide many different listing filter options which means that we did have to construct queries dynamically based on the provided filter criteria, we decided to introduce [PyPika](https://github.com/kayak/pypika), which is a lightweight query builder. It mainly provided us with the required builder classes such that we did not need to manually construct large queries by using string concatenation.  
  
The following images provides an overview of the repository package:  
![](https://drive.google.com//uc?id=1N7TMH2xSJ6eC6FEKHIzb1NEma8-TPwl-)
We have different repositories to handle each of the datasets. With testability in mind, we split up query building and query execution, such that we could test these steps separately in unit and integration tests respectively. Further, we only have a single repository dedicated to provide data for our (Heatmap-) Layers and use a strategy pattern to switch between crime, complaints and health (rat sightings) datasets. Each strategy implements its own query and row/object mapping. Independent of the chosen strategy, the returned object model has one common structure containing all the incidents (which can be rat sightings, reported crimes or complaints). On the other hand, the RecommendationsRepository implements our listing recommendations logic and thus also needs access to the main dataset.  
  
### Recommendations:  
We use a similarity score to compute recommendations for a given a target (listing). First, we gather all listings taking the provided filter criteria into account. We then go through all listings and scale all relevant (numerical) features between 0 and 1 and encode categorical features (such as room_type) into a numeric value. Next, computed the sum of all relevant features and searched for the closest distances to the target listing. Finally, we would sample a small subset of 20 listings of which 5 were randomly selected to be the recommended listings. By introducing a minor degree of randomness, we avoid always getting the same recommendations for a given listing. We used the library [scikit-learn ]([https://scikit-learn.org/stable/](https://scikit-learn.org/stable/)), more specifically its [MinMaxScaler](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.MinMaxScaler.html) and [NearestNeighbors](https://scikit-learn.org/stable/modules/neighbors.html) implementations.  
One consideration we had for these computations was that in case we encountered any sort of performance issues related to this process, such that it was too slow to be reasonably integrated into an UI, we could have either cached these values or compute them once and further enhance our dataset. This would have only be possible because our dataset did not change. However, there was no need for such optimisations and we did not apply these steps.  
  
### Scraping AirBnB Images  
We used [Selenium Kora](https://github.com/korakot/kora), which provides convenient out-of-the box tools to directly run Selenium in a Python notebook without any driver setup. We then used the unique listing IDs to visit its official AirBnB page and scrape its images by looking for the web container that contains the desired image urls. Since we did not have any means to host these images we just rely on their hosting by saving its direct image url. The entire script took a few hours to complete but ultimately we could enhance our initial dataset with image urls. It must therefore be noted that the integrated images are dependent on the availability of the acquired links.