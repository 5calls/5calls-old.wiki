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
    address: string; // cachedAddress

    // automatically geolocating
    geolocation: string; // cachedGeo,
    geoCacheTime: string; // cachedGeoTime,
    allowBrowserGeo: string; // cachedAllowBrowserGeo,
    cachedCity: string; // cachedCity

    // local user stats
    userStats: string;  // localStats

    // view state
    getInfo: boolean; *** used in app.js and content.js
    activeIssue: boolean; *** used in app.js
    completeIssue: boolean; *** no longer used
    askingLocation: boolean;
    fetchingLocation: boolean; // cachedFetchingLocation,
    validatingLocation: boolean;  // receiveActiveIssues() reducer	
    locationFetchType: enum; // cachedLocationFetchType,
    contactIndices: string[]; // initialized as an object in Choo app
    completedIssues: IIssue[]; // completedIssues;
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