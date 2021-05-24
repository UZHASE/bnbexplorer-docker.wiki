* [REST API Documentation](https://bnbexplorer-backend.herokuapp.com/api/v1/airbnb-explorer/ui)
* [Backend source code documentation](https://uzhase.github.io)
* [Frontend source code documentation](https://uzhase.github.io/bnbexplorer-frontend/index.html)

# Frontend
The documentation of the frontend source code was automatically generated using [JSDoc](https://github.com/jsdoc/jsdoc) and [better-docs](https://github.com/SoftwareBrothers/better-docs), an extension for JSDoc that enables various styling options.
We chose JSDoc for its integrated IDE type support as well as for its clean and simple syntax. The extension better-docs was added to create a more visually appealing documentation, as well as getting access to options to document React Components.

We decided to host the documentation using Github pages directly on the repository. 
This is done in an automated fashion using Github Actions, where the docs are updated on every commit on the main branch and then hosted on the Github page.




# Backend
## Source code
The documentation of the backend source code was done using [sphinx](https://www.sphinx-doc.org/en/master). The tool is actively maintained and provides a simple setup to customize the documentation of the whole codebase. As we already used doc strings in our python code for documentation, nothing further had to be done and the documentation could be generated. The output of the document generation are HTML files. We decided to host them on a dedicated GitHub page.

In order to keep the documentation in sync with the source code, we created two scripts which generate the documentation HTML files and upload them to the GitHub Page.


## REST API (Cristian)
