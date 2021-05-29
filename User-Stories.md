# User Stories

Following is a list of our initial User Stories. It must be noted that the only User Story that was not fully implemented was the  one. As part of our Sprint 4 planning session, we decided not to implement this feature because we thought that it was too big of a feature and hence could be part of an own application. Consequently, it would lead to an overloaded UI and we needed to adapt our intended UI design just for this User Story in the last few weeks. At the start of the project, the User Story was labeled with low priority and thus was intended to be more of a nice-to-have feature, in case we still have time for it. Therefore, we did not fully elaborate the concept of this idea. However, the first part of this story is a supported feature as part of . We used [Google Places API](https://developers.google.com/maps/documentation/places/web-service/overview) query features in which a user can search for a desired attraction and pin it on the map. By taking into account the applied filter criteria, nearby AirBnB listings are displayed on the map.
 

## Story 0 - Access Management
As a user, I want to access all services of the application without any registration or authentication process in order to benefit form the service as fast and convenient as possible.

Priority: Critical

Acceptance Criteria:
The user can access all services without registration or authentication.

## Story 1 - Listings Map
As a user, I want to view all NYC AirBnB listings on a zoomable and pannable map of NYC in order to get an overview of the geographical distribution of the listings.

Priority: Critical

Acceptance Criteria:
A pin for each listing is rendered on the map

## Story 2 - Listings Summary
As a user, I want to view a summary of an individual listing by selecting a listing on the map. The summary shall include the name, price, host, room type, min. nights, review of the selected listing.

Priority: High

Acceptance Criteria:
A summary of the listing containing the specified information is rendered inline.

## Story 3 - Query a place of interest
As a user, I want to query an arbitrary place of interest in NYC and have it pinned out together with the all AirBnB listings on the map. This helps me establishing a geographical relationship between any point of interest and the given AirBnB listings. (e.g. a particular museum)

Priority: Low

Acceptance Criteria:
The user can use a search field to query a point of interest which is rendered as a pin on the map.

## Story 4 - Layers on map
As a user, I want to be able to toggle individual layers that overlay the existing map displaying additional geo-spatial information in order to put listings and the additional layer information into geographical context.

Priority: Medium

Acceptance Criteria:
- Layers can be toggled on top of the map
- The underlying information is still visible through the layer

## Story 5 - Transit layer
As a user, I want to toggle a "Transit" layer in order to view public transportation options on the map.

Priority: Medium

Acceptance Criteria:
When the layer is toggled, public transportation options are displayed on the map

## Story 6 - Crime layer
As a user, I want to toggle a "Crime" layer in order to view crime frequency of the different NYC districts on the map.
Priority: Low

Acceptance Criteria:
When the layer is toggled, areas with higher crime frequency are graphically distinguishable from areas with lower crime frequency

## Story 7 - Rat layer
As a user, I want to toggle a "Rat" layer in order to view the frequency of rat encounters for the different NYC districts on the map.
Priority: Low

Acceptance Criteria:
When the layer is toggled, areas with higher number of rat sightings are graphically distinguishable from areas with lower number of rat sightings

## Story 8 - Search Bar
As a user, I want to have a search bar, such that I can quickly find a specific AirBnB on the map.

Priority: Critical

Acceptance Criteria:
- Search Bar matching AirBnBs by name or host ID
- Search result is visualized on the map

## Story 9 - Public Transport
As a user, I want to see public transport on the map, such that it helps me to locate AirBnBs with sufficient public transport options. This is an important criteria for my AirBnB selection, because I want to have adequate public transport options from the place I will stay at.

Priority: Critical

Acceptance Criteria:
- Map displays available public transport options

## Story 10 - Filter Options
As a user, I want to apply basic filters to change the number of listed AirBnBs on the map. This helps me to find preferable AirBnBs and reduces the information load.

Priority: Critical

Acceptance Criteria:
- Filter option 'neighbourhood' (location)
- Filter option 'neighbourhood' (area)
- Filter option 'room type'
- Range slider 'price range'
- Filter option 'minimum nights'
- Filter option 'availability'
- Filter option 'reviews per month'
- Filter option 'host'
- Filter option 'listings per host'



## Story 11 - AirBnB Score
As a user, I want the app to calculate an AirBnB score, such that it is easier to indentify preferable AirBnBs without having to navigate manually search for them on the map. The score should be calculated based on my selected filter preference and be visible either opon clicking on a listing or be visualized on the map as a filter.

Priority: Low

Acceptance Criteria:
- AirBnB score based on filter preference
- AirBnB score is visible either upon clicking a listing or visualized on the map



## Story 12 - Review List
As a user, I want to browse through available reviews for AirBnB listings, such that I can choose the most trusted AirBnBs. This will help me to choose between suitable AirBnBs.

Priority: Low
Acceptance Criteria:
- List of reviews per AirBnB is displayed



## Story 13 - Review Summary
As a user, I want to have a quick overview of amount of reviews (total and recent) for each AirBnB listing, such that I can focus on the most trusted AirBnBs on the map.
This overview should be available upon clicking on a listing on the map.

Priority: Medium

Acceptance Criteria:
- Upon clicking a listing, it should show a basic overview of all reviews (total and recent)



## Story 14 - Distance to Attractions
As a user, I want the app to display (a set of) the closest AirBnBs based on a selection of attractions on the map, such that I can choose the closest AirBnB for my vacation plan and thus reduce the cost for public transport. The attractions therefore should be pinnable and shall be submitted by a button.

Priority: Low

Acceptance Criteria:
- Pinnable locations which are temporarily saved
- Button to calculate the closest AirBnB based on the pinned locations
