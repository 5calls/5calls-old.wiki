#### 5 Calls Redux State Management (work-in-progress)

------------------------------------------------------
Entities
```
interface IIssue {
  id: number;
  name: string;
  reason: string;
  script: string;
  contacts?: IContact[];
  inactive: boolean // should this be an enum (active, inactive or dead)
}

interface IContact {
  name: string;
  phone: string;
  photoURL?: string;
  party: string; // enum ???
  state: string;
  area?: string;
  fieldOffices?: IFieldOffice[]
}

interface IFieldOffice {
  city: string;
  phone: string;
}

```
Application State
```
    // remote data
    activeIssues: IIssue[];
    moreIssues: IIssue[]; // renamed inactiveIssues
    totalCalls: number;
    splitDistrict: boolean; // logic requires full address entry (city & state not required)

    // manual input address
    address: string; // cachedAddress - street, city, state entered

    // automatically geolocating
    // There might be opportunity for consolidation of data here?????
    geolocation: string; // cachedGeo
    geoCacheTime: string; // cachedGeoTime
    allowBrowserGeo: boolean; // cachedAllowBrowserGeo - overrides in 5 seconds if choice is not allowed
    cachedCity: string; // cachedCity - set by IPinfo

    // local user stats
    userStats: string;  // cached localStats - list of all calls

    // view state
    askingLocation: boolean;
    fetchingLocation: boolean; // cachedFetchingLocation,
    ****validatingLocation: boolean;  // receiveActiveIssues() reducer - put in location component local state???	
    locationFetchType: enum; // cachedLocationFetchType (IP_INFO, ADDRESS, BROWSER_GEOLOCATION)
    contactIndices: string[]; // initialized as an object in Choo app
    completedIssues: string[]; // cached completedIssues - list of issue ids
```
Reducers
```
* remoteData
   issues: IIssue[] 
   activeIssues: IIssue[]
   inactiveIssues: IIssue[]
   splitDistrict: boolean 

* reportData
   totalCalls: number // call count

* locationInfo
   address: string
   geolocation: string
   geoCacheTime: string
   allowBrowserGeo: boolean
   cachedCity: string
   locationFetchType: enum

* locationProcessing - asking and fetching location
   askingLocation: boolean
   fetchingLocation: boolean

* userStats - in localstorage
   userStats: string

* callState
   contactIndices: string[]
   completedIssues: string[]

* viewState - ???????
```
Thunks
```
* remoteData
* reportData
* locationProcessing
```