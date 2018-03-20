## Choo to React-Redux-TypeScript Port Planning
--------------------------------------------------
##### NOTE: The React-Redux-TypeScript version of the 5 Calls web application was deployed in early September, 2017. This section of the wiki documents the planning and development process used to facilitate the transformation of the application from the Choo framework to the new framework. A complete description of the new version is found in the [React Application Architecture and UI State Management](/5calls/5calls/wiki/React-Application-Architecture-and-UI-State-Management) document.
--------------------------------------------------

This section of the wiki is devoted to planning the port of [5 Calls website](https://5calls.org) code from [Choo](https://github.com/yoshuawuyts/choo) to the [React](https://facebook.github.io/react/) UI library with [Redux](http://redux.js.org/) state management and [TypeScript](https://www.typescriptlang.org/) to promote type safety. This path was decided based discussions in [Issue #260](/5calls/5calls/issues/260). This work is considered to be a port rather than an upgrade since the UI design and functionality will not change.

We are trying to not get too much into the weeds with these documents. What that means is we are focusing on high-level concepts and major application features. The missing details will emerge during application implementation.

#### [Legacy Choo Frontend Application Structure](/5calls/5calls/wiki/Legacy-Choo-Frontend-Application-Structure)
#### [Choo Call Sequence and Data Flow](/5calls/5calls/wiki/Choo-Data-Flow)
#### [Location and User Contact Coordination](/5calls/5calls/wiki/Location-and-User-Contact-Coordination)
#### [Proposed React Component and Folder Structure](/5calls/5calls/wiki/Proposed-React-Component-and-Folder-Structure)
#### [Redux State Management](/5calls/5calls/wiki/Redux-State-Management)
#### [React Redux Unit Testing Options](/5calls/5calls/wiki/React-Redux-Unit-Testing-Options)
#### [React Redux Port Implementation (initial in-progress work)](/5calls/5calls/wiki/React-Redux-Port-Implementation)
