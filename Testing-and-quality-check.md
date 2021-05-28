The testing and quality check in the continuous integration fashion.

# frontend
In the frontend we used [jest](https://jestjs.io/) in conjunction with the [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/) to run automated test suites for our javascript code and React components. These tests were included in the [Travis-CI](https://travis-ci.com/) pipeline to be performed whenever _(a)_ a new commit was made on the `main` and `dev` branch or _(b)_ a pull-request was created to merge into either `dev` or `main`. 

Furthermore, the coverage achieved by those tests were taken into account by [SonarCloud](https://sonarcloud.io/), to measure the quality of the code, resulting in a quality gate, whose metrics needed to succeed certain thresholds, lest the build would fail.

Additionally, we drafted a number of tests with [Selenium IDE](https://www.selenium.dev/selenium-ide/). Those test however we were unable to integrate into the CI pipeline, hence they need to be ran manually, which reduces their usefulness, especially since the result of such runs are not taken into account by SonarCloud.

# backend
