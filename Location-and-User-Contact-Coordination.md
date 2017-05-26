## Coordination of Location and User Contact Lookups (work-in-progress)

The issues that are shown on the 5 Calls front-end are obtained from the back-end with each issue having the appropriate political contacts (member of Congress, Governor, AG, etc) attached. But the user's location needs to be know so the proper contacts can be shown with each issue. The coordination of location and issue/contact lookups is the subject of this page.

### Location Lookup Sequence
1. Lookup in cache 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &#8659; Not found

2. Geolocation Lookup

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &#8659; Not allowed or timed out

3. ipinfo.io Lookup

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &#8659; Lookup fails or user perceives it as not accurate

4. User Address Entry

### Contact Lookup Sequence
1. Initial page load

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &#8659;

2. Issue API Lookup initiated with no address

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &#8659;

3. Issues returned without contacts

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &#8659;

4. Location lookup finishes (depending on timing, steps 1-3 may be skipped)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &#8659;

5. Issue API Lookup initiated with address

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &#8659;

6. Issues returned with contacts
