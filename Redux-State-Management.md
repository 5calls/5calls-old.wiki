### 5 Calls Redux State Management (work-in-progress)

This page explores Redux state management, focusing on major Entities, Application State, Reducers and Thunks. Action Creator definitions will be occur as the application is implemented.

-----------------------
#### Entities
```
interface IIssue {
  id: number;
  name: string;
  reason: string;
  script: string;
  contacts?: IContact[];
  inactive: boolean // should this be an enum (active, inactive or dead)?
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

interface UserStat {
  all: string[];
  contactedCount: number;
  voiceMailCount: number;
  unavailableCount: number;
}

enum LocationFetchType {
   IP_INFO, ADDRESS, BROWSER_GEOLOCATION
}

```
#### Application State
```
    // remote data
    activeIssues: IIssue[];
    moreIssues: IIssue[]; // renamed inactiveIssues
    totalCalls: number;
    splitDistrict: boolean; // logic requires full address entry (city & state not required)

    // manual input address
    address: string; // cachedAddress - street, city, state entered

    // automatic geolocation
    // There might be opportunity for consolidation of data here?????
    geolocation: string; // cached
    geoCacheTime: string; // cached
    allowBrowserGeo: boolean; // cached - overrides in 5 seconds if choice is not allowed
    cachedCity: string; // cached - set with ipinfo call

    // local user stats
    userStats: UserStat[];  // cached - array of call data

    // view state
    askingLocation: boolean;
    fetchingLocation: boolean; // cached
    locationFetchType: LocationFetchType; // cached
    contactIndices: string[]; // contact id array
    completedIssues: string[]; // cached - issue id array
```
#### Reducers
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
   locationFetchType: LocationFetchType

* locationProcessing - asking and fetching location
   askingLocation: boolean
   fetchingLocation: boolean

* userStats - in localstorage
   userStats: UserStat[]

* callState
   contactIndices: string[]
   completedIssues: string[]

```
#### Thunks
```
* fetchActiveIssues 
  - gets issue list with associated contacts
* fetchInactiveIssues 
  - gets issue list with associated contacts
* fetchReport
  - gets total call count
* fetchLocationByIP
  - uses ipinfo.io
* fetchLocationByBrowserGeolocation
  - uses navigator.geolocation


```