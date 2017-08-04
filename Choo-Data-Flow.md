## Call Sequence and Data Flow of the Choo App (as of 8/2/17) ##
--------------------------------------------------------------------------------------------------
This page lays out the data flow and call sequence for selected use cases of the Choo version of the 5calls front end.

A few notes on the pseudocode below:
* Function calls are indented below caller function
* Return values of reducers are last in the call sequence and represented as state = {...state_props}
* The terms 'exists' and 'not exist' represent: (object_ref === true ? 'exists' : 'not exists')
```
--------------------------------------------------------------------------------------------------
1. User navigates to home page
--------------------------------------------------------------------------------------------------
main.js 
  global variables set: 
  -> set cachedAddress from localStorage['org.5calls.location'] 
  -> set cachedGeo from localStorage['org.5calls.geolocation'] 
  -> set cachedAllowBrowserGeo from localStorage['org.5calls.allow_geolocation'] 
  -> set cachedLocationFetchType from cachedAllowBrowserGeo (true='browserGeolocation', false='ipAddress' )
  -> set cachedGeoTime from localStorage['org.5calls.geolocation_time']
  -> set cachedCity from localStorage['org.5calls.geolocation_city']  
  -> set cachedFetchingLocation to true if cachedCity exists
  -> set cachedLocationFetchType to 'address' if cachedAddress exists
  -> set completedIssues from localStorage['org.5calls.completed']
  -> set cachedUserLocale from localStorage['org.5calls.userlocale'] or navigator.language
  -> set window.userLocale = cachedUserLocale
  -> set localStats from localStorage['org.5calls.userStats']
  
  -> startup() reducer called by 'onload' event handler in top-level component of most pages
  
    -> Conditional logic to fetch location by browser, ipinfo.io or state
      - skipped if there are no active issues in state or state.geolocation does not exist 
      IF ((state.allowBrowserGeo !== false && navigator.geolocation) &&
          state.locationFetchType === 'browserGeolocation' && state.geolocation == '') 
      -> fetchLocationByBrowswer() reducer 
        -> navigator.geolocation.getCurrentPosition(geoSuccess(), geoError()); // args are func refs
          -> geoSuccess(position) function
            -> window.clearTimeout(slowResponseTimeout) // function handle
            -> set long & lat vars from position.coords object // uses Math.floor to normalize values
              -> if long & lat exist
                -> allowBrowserGeolocation(true) reducer
                  -> store['org.5calls.allow_geolocation'] = true
                -> setBrowserGeolocation(`${lat} , ${long}`) reducer
                  -> setGeolocation(data) reducer
                    -> store['org.5calls.geolocation'] = data
                  -> fetchActiveIssues()
                    -> see fetchActiveIssues() data flow in #2
              -> else
                -> fetchLocationBy('ipAddress') reducer **
                  -> setLocationFetchType(data)
                    -> set askingLocation = (data === 'address')
                    -> state = { locationFetchType: data, askingLocation: askingLocation, 
                      fetchingLocation: !askingLocation }
                  -> startup() recursive call
          -> geoError() function
            -> window.clearTimeout(slowResponseTimeout) // function handle
            -> handleBrowserLocationError(error) reducer
      // set timeout function used for slow response      
      -> slowResponseTimeout = window.setTimeout(handleSlowResponse, 5000); // 5000 milis
        -> handleSlowResponse() function setTimeout() argument
          -> fetchLocationBy('ipAddress') reducer
            -> see fetchLocationBy() call sequence above 
      ELSE IF (state.locationFetchType === 'ipAddress' && state.geolocation == '')
      -> fetchLocationByIP() reducer
        -> http request to https://ipinfo.io/json
            -> response.status === 200
              -> parse response
                -> response.city exists
                  -> receiveIPInfoLoc()
                  -> fetchActiveIssues()
                -> response.city DOES NOT exist
                  -> fetchLocationBy('address')
                    -> see fetchLocationBy() call sequence above 
              -> parse response error
                -> fetchLocationBy('address')
                  -> see fetchLocationBy() call sequence above 
            -> response.status !== 200
              -> fetchLocationBy('address')
                -> see fetchLocationBy() call sequence above 
      ELSE IF (state.address !== '' || state.geolocation !== '')
      -> fetchingLocation(data) reducer
        -> state = {fetchingLocation: data}
      -> fetchActiveIssues() reducer  
        -> see fetchActiveIssues() below
        
    -> fetchDonations() reducer
      -> http call to donation URL on AWS
        -> receiveDonations(response)
          -> parse donations from response
          -> if donations.goal exists
            -> parse out amount (=goal) and total
            -> state = { donations: {goal: goal, total: total} }
      
    // startup() calls end
--------------------------------------------------------------------------------------------------
2. User submits new address:
--------------------------------------------------------------------------------------------------
 Click 'Change Location' button -> enter address or zip code -> Click 'Go' button -> 
 issuesLocation.submitAddress() ->
 setLocation(state, address) reducer -> 
    -> setAddress(state, address) reducer -> localStorage['org.5calls.location'] = address -> 
      -> state = {address: address, askingLocation: false, validatingLocation: true}
    -> fetchActiveIssues() effect -> http call to API with address param -> https response ->
      -> setCachedCity(state, response) reducer -> response.normalizedLocation -> 
        localStorage['org.5calls.geolocation_city'] = response.normalizedLocation  
        -> state = {cachedCity: response.normalizedLocation}
      -> receiveActiveIssues(state, response) reducer -> parse town hall data from 
      response.divisions into divisions var 
        -> state = {
            activeIssues: response.issues,
            splitDistrict: response.splitDistrict,
            invalidAddress: response.invalidAddress,
            divisions: divisions,
            validatingLocation: false
          }
        -> fetchTownHallData() reducer -> http request to townhallproject-86312.firebaseio.com URL 
          -> response.status === 200 -> receiveTownHallData() reducer -> townHallUtils.filterForLocalEvents() 
            -> state = {localEvents: parsedEvents.slice(0,3)} /* 1st 3 events*/
          -> response.status !== 200 -> receiveTownHallDataError() -> state = {localEvents: []}
        -> mergeIssues() reducer ->  combine active and inactive issues into issues var 
          -> merge issueCategories with individual issues 
          -> state = {issues, contactIndices,issueCategories: issueCategories.sort()};
--------------------------------------------------------------------------------------------------
```