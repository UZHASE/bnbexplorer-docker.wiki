How the challenges and issues were addressed.

GitHub DocGen plugin fork for react components

# GitHub Google Maps library fork
To properly visualize the listing locations on a map, we decided on using [`google-map-react`](https://github.com/google-map-react/google-map-react). However, the library did not support all of the necessary features that we envisioned for the application. To be concrete, this means that it lacks the capability to display multiple different heat-map layers simultaneously.

Hence, we decided to crate a fork of the library and implement the feature ourselves. The implementation per se was feasible. The problem started when we looked into how libraries which are not published [npm](https://www.npmjs.com/) packages, hence need to be pulled from a GitHub repository directly, could be integrated into our CI pipeline. 

The main issue was that the library, since it is still in its raw source-code form, needs to be built somewhere along the way in the CI pipeline, otherwise it can not be utilized by the deployed application. We followed numerous guides and attempted numerous package scripts provided by npm and heroku (where we deploy our application), such as `npm postinstall`, `npm prebuild` and `heroku post-build` which could build the library once it was pulled from the GitHub repository. However, none of the aforementioned approached worked in our case, since the package was set up to not include the source code when being pulled, but only the built package.

Ultimately, we decided to comply with that setup and simply upload the finished build files directly to the repository, meaning no special scripts needed to be used to get the library working. We are considering creating a pull-request to the official library such that it could provide the added support for multiple heatmaps out of the box.

# Automated React Component Documentation
As outline in the section about fronted code documentation, we opted to used [JSDoc](https://jsdoc.app/) to generated automated HTML files for our documentation page, based on code annotations. For plain JavaScript this works fine. The [GitHub Actions](https://docs.github.com/en/actions) we used to generated the documentation on each commit on the `main` branch and to deploy it to [GitHub Pages](https://pages.github.com/) did also work nicely.

The issue here is with extending this setup to include automated documentation generation for React Components. This can be achieved by using the respective beta-feature of the JSDoc extension [better-docs](https://github.com/SoftwareBrothers/better-docs). It is worth noting, that