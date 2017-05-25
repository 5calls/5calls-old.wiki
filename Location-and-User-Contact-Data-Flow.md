## Location and User Contact Information Flow (work-in-progress)

This page is designed to discuss the use of location to get a user's contacts for to his/her congressional district

### Location Lookup Sequence
 Geolocation Lookup

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &#8659; Not allowed or timed out

 ipinfo.io Lookup

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &#8659; Lookup fails or user perceives it as not accurate

 User Address Entry

### Contact Lookup Sequence

Initial page load

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &#8659;

Issue API Lookup initiated with no address

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &#8659;

Issues returned without contacts

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &#8659;

Location lookup finishes

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &#8659;

Issue API Lookup initiated with address

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &#8659;

Issues returned with contacts
