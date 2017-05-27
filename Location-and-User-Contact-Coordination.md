## Coordination of Location and User Contact Lookups (work-in-progress)

The issues that are shown on the 5 Calls front-end are obtained from the back-end with each issue having the appropriate political contacts (member of Congress, Governor, AG, etc) attached. But the user's location needs to be know so the proper contacts can be shown with each issue. The coordination of location and issue/contact lookups is the subject of this page.

https://github.com/5calls/5calls/tree/wiki-assets/Location-and-User-Contact-Coordination/Location-ContactCoordination.png


![Location Contact Coordination diagram](https://github.com/5calls/5calls/tree/wiki-assets/Location-and-User-Contact-Coordination/Location-ContactCoordination.png)


### Location Lookup Sequence
1. Lookup in cache 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &#8659; Not found

2. Geolocation Lookup

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &#8659; Not allowed or timed out

3. ipinfo.io Lookup

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &#8659; Lookup fails or user perceives it as not accurate

4. User Address Entry

### Issue/Contact Lookup Sequence

1. Location lookup completes (any one of the 4 steps above is successful)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &#8659; Issue API lookup initiated with location (address param)

2. Issues returned with contacts

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &#8659; Location is a split district

3. Request Use enter detailed street address (city & state optional)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &#8659; Location lookup with detailed address

4. Issues returned with proper district contacts
