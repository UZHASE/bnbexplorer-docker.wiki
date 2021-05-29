# Idea
The goal was to create an application that works with the AirBnB dataset and provides the following basic functionalities:
* Visualisation of listing locations in their respective context (meaning in New York City (NYC))
* Filtering possibilities by various criteria to narrow down the group of shown listings

The capabilities listed so far are purely a visualisation of the already present base data set. Thus, to extend the scope further, additional functionalities were added:
* Google Maps Places search and Traffic network overlay
* Heatmap Layers for Crimes, Complaints and Rat encounters (as an indicator for poor cleanliness)
* Recommendations based on currently selected listing and applied filter settings
* Additional data for the listings present in the AirBnB dataset, such as images scraped directly from AirBnB and reviews

To achieve that, numerous additional datasets need to be integrated with the AirBnB dataset in the backend and algorithm needs to be applied to derive the recommendations. In the frontend, the Google Maps Place search needs to be added and the heatmap overlays need to be initiated. All of that is what sets our application apart from a simple AirBnB visualiser. The main benefit thus is convenience. Users will not have to have a separate browser tab open to inform themselves about crime rates or to open Google Maps and see where the listing of interest is situated, it's all provided in a single application.

# Motivation
The AirBnB dataset seemed to us to be the most useful, as it is something that, given access to e.g. the actual AirBnB API, could rather easily allow our application to be converted from a proof of concept with historical data to an app which uses live data. THis then provides extra motivation to really focus on what kind of functionalities we all would actually want to see on an AirBnB listing search app.

From a technical point of view, it allowed the frontend team to get hands-on with the Google Cloud services in form of the Places search and the Google Maps Integration, as that is something we have had no experience with so far. Furthermore, it gave to backend team an opportunity to hone their data processing and acquisition skills, think of combining reviews with the existing AirBnB dataset and systematically scraping images from AirBnB.

Given all that, we saw an application such as this is a good opportunity to rely on what skills we already had to build the fundamentals of the app, whilst the more advanced features require research and the acquisition of new skills. All in all it is a good occasion for learning.