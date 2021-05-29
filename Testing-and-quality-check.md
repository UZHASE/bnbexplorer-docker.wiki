The testing and quality check in the continuous integration fashion.

# frontend
In the frontend we used [jest](https://jestjs.io/) in conjunction with the [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/) to run automated test suites for our javascript code and React components. These tests were included in the [Travis-CI](https://travis-ci.com/) pipeline to be performed whenever _(a)_ a new commit was made on the `main` and `dev` branch or _(b)_ a pull-request was created to merge into either `dev` or `main`. 

Furthermore, the coverage achieved by those tests were taken into account by [SonarCloud](https://sonarcloud.io/), to measure the quality of the code, resulting in a quality gate, whose metrics needed to succeed certain thresholds, lest the build would fail.

Additionally, we drafted a number of tests with [Selenium IDE](https://www.selenium.dev/selenium-ide/). Those test however we were unable to integrate into the CI pipeline, hence they need to be ran manually, which reduces their usefulness, especially since the result of such runs are not taken into account by SonarCloud.

# backend
We used [Pytest](https://docs.pytest.org/en/6.2.x/) to run our automated test suite in the backend. More specifically,  a combination of unit and integration tests were created to make sure that we implement the desired functionality. With unit tests, we test a single method based on a few edge cases. We tested each method against the most common forms of user input for given input parameters. As the persistance layer is heavily dependant on the database, we created extensive integration tests to test data retrieval from our database. As for our controller layer, we did not create specific tests for this part of the application, since there is no business logic involved at this level of the application. However, we do have a few sanity integration tests which calls a given endpoint and thus validates the response against our OpenAPI scheme.

As already mentioned in the frontend part, we ran our automated test suite as part of our CI/CD pipeline on TravisCI. Further, all tests needed to pass in order to successfully merge a Pull Request on both `main` and `develop` branches. Finally, we integrated Sonarcloud which gives us an overview of the quality of our codebase, including coverage, test smells, security issues, and many more.