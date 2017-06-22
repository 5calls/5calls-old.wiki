### 5 Calls Redux State Management

This page explores Redux state management, focusing on major Entities, Application State, Reducers and Thunks. Action Creator definitions will be occur as the application is implemented.

----------------------
#### Entities
```
interface IIssue {
  id: number;
  name: string;
  reason: string;
  script: string;
  contacts?: IContact[];
  inactive: boolean; // should this be an enum (active, inactive or dead)?
}


interface IContact {
  name: string;
  phone: string;
  photoURL?: string;
  party: string; // enum ???
  state: string;
  area?: string;
  fieldOffices?: IFieldOffice[];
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

It should be noted that as application development proceeds, some application state listed here may be more appropriately part of local component state

```
    // remote data
    activeIssues: IIssue[]; // includes contacts
    moreIssues: IIssue[]; // renamed inactiveIssues - includes contacts
    splitDistrict: boolean; // if true, location lookup is required by address (city & state is optional) to fetch the user's issues with correct contacts
    invalidAddress: boolean;
    normalizedLocation: string; // used to set cached city

    // report data
    totalCalls: number;

    // location-related
    locationFetchType: LocationFetchType; // cached
    // manual input address
    address: string; // cachedAddress - zip code or street, city & state entered
    validatingLocation: boolean; // location being validated
    fetchingLocation: boolean;  // location being fetched
    askingLocation: boolean;
    // automatic geolocation
    // There might be opportunity for consolidation of data here?????
    geolocation: string; // cached
    geoCacheTime: string; // cached
    allowBrowserGeo: boolean; // cached - overrides in 5 seconds if choice is not allowed
 
    // local user stats
    userStats: UserStat[];  // cached - array of call data

    // call state
    currentIssue: IIssue;
    contactIndexes: string[]; // contact indexes array
    completedIssueIds: string[]; // cached - issue id array
    showFieldOfficeNumbers: boolean; // true when field office numbers link is selected
```
#### Reducers

Reducers are listed with state they will be processing

```
* remoteData
   activeIssues: IIssue[];
   inactiveIssues: IIssue[];
   splitDistrict: boolean; 

* reportData
   totalCalls: number; // call count

* locationInfo
   locationFetchType: LocationFetchType;
   address: string; // can be zip code or full address
   invalidAddress: boolean; 

   geolocation: string;
   geoCacheTime: string;
   allowBrowserGeo: boolean;
   cachedAddress: string;
   cachedCity: string;
   
* locationProcessing 
   askingLocation: boolean; 
   fetchingLocation: boolean; // location being fetched
   validatingLocation: boolean;  // location being validated 

* userStats - in localstorage
   userStats: UserStat[];

* callState
   currentIssue: IIssue;
   contactIndexes: string[];
   completedIssueIds: string[];
   showFieldOfficeNumbers: boolean;

```
#### Middleware Thunks

Thunks are responsible for asynchronous interactions with the backend or local storage, dispatching resulting data to the Redux store.

```
* fetchActiveIssues 
  - gets active issue list with associated contacts
  - requires an address entered by the user or obtained using ipinfo.io or browser geolocation API
  - if splitDistrict===true, then a location lookup is required using address (city & state is optional) to get an issue list with proper contacts 

* fetchInactiveIssues 
  - gets inactive issue list with associated contacts
  - requires an address entered by the user or obtained using ipinfo.io or browser geolocation API
  - if splitDistrict===true, then a location lookup is required using address (city & state is optional) to get an issue list with proper contacts 

* fetchReport
  - gets total call count

* fetchLocationByIP
  - uses ipinfo.io
  - returned {ip: string; hostname: string; city: state; region: string /*state*/; loc: string /*long,lat*/;org: string/*internet provider*/; postal: string /*zip code*/}

* fetchLocationByBrowserGeolocation
  - uses navigator.geolocation API

```