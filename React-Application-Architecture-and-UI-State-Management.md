## 5 Calls Component and UI State Management Architecture

### A. React Presentational Components
  1. These components encompass UI fragments composed together into a rendered web page.
  2. In the 5 Calls application, a Page component encapsulates each page 
      1. HomePage, CallPage, GroupPage, ect...
  3. The Layout component nests in the Page component
      1. contains Header, Footer, Navigation and Sidebar components
          1. Sidebar holds the Location and IssuesList
  4. Page specific components are also be nestled inside a Page component

### B. Redux state management
  1. The 5 Calls application's Redux store maintains application state including:
      1. the user's geolocation 
      2. issues and representative contacts fetched when the application is initially rendered
      3. issues completed by user
      4. user call statistics
      5. react-router routing state
  2. Redux actions are invoked by application events and passed to Redux reducers to change application state in the Redux store which dispatches the changes to parts of the application that uses the state to change the UI or invoke other actions.

### C. React Container Components
  1. Container components are used to pass state from the Redux store to the props of nested presentational components in a loosely coupled way. 
      1. HomePageContainer, CallPageContainer, LayoutContainer, etc.
  2. The react-redux connect() function connects the container to the encapsulated presentational component

### D. Browser Local Storage
  1. The redux-persist library is used to automatically persist parts of application state to the browser's local storage that is reconsituted into the Redux store when the user revisits the 5 Calls web site.

### E. Language Translation
  1. The i18next, react-i18next and i18next-browser-languagedetector libraries were used for English or Spanish translation of the 5 Calls application's content. 
  2. Translated content is contained in JSON files (en.json and es.json) with the same keys used for each language. 
  3. The keys were used in the JSX to indicate where the translated content should be rendered.
  4. The higher-order component encapsulated in the translate() function of the react-i18next library was used to replace the JSX translation keys with the appropriate English or Spanish content.
