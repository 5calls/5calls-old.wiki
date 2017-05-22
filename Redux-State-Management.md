#### 5 Calls Redux State Management (work-in-progress)

State
```
    // remote data
    issues: [], - the 'merged' active and more issues????? 
    activeIssues: [],
    moreIssues: [], - renamed inactiveIssues
    totalCalls: 0,
    splitDistrict: false, 

    // manual input address
    address: string - cachedAddress,

    // automatically geolocating
    geolocation: string // cachedGeo,
    geoCacheTime: string // cachedGeoTime,
    allowBrowserGeo: string // cachedAllowBrowserGeo,
    cachedCity: string // cachedCity

    // local user stats
    userStats: string  // localStats

    // view state
    getInfo: boolean *** used in app.js and content.js
    activeIssue: boolean *** used in app.js
    completeIssue: boolean *** no longer used
    askingLocation: boolean
    fetchingLocation: boolean // cachedFetchingLocation,
    validatingLocation: boolean  // receiveActiveIssues() reducer	
    locationFetchType: cachedLocationFetchType,
    contactIndices: {},
    completedIssues: completedIssues,
```
Reducers
```
* remoteData
   issues: string[] 
   activeIssues: string[]
   inactiveIssues: string[]
   splitDistrict: boolean 

* reportData
   totalCalls: number - call count

* locationInfo
   address: string,
   geolocation: string,
   geoCacheTime: string,
   allowBrowserGeo: boolean
   cachedCity: string,
   locationFetchType: enum,

* locationProcessing - asking and fetching location
   askingLocation: boolean
   fetchingLocation: boolean

* userStats - in localstorage
   userStats: string

* callState
   contactIndices: string[],
   completedIssues: string[],

* viewState - ???????
```
Thunks
```
* remoteData
* reportData
* locationProcessing
```