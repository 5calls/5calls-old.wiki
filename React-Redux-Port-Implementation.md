## Implementation Notes on the port of the Choo front-end to React-Redux

A starter for the port of the 5 Calls front-end from Choo to React-Redux is temporarily being held in [this repository](https://github.com/cdoremus/5calls-react-port) (note PRs showing active work being done in the development branch). The latest application build is [hosted here](http://104.236.37.184/).

As noted in the [repository's Readme file](https://github.com/cdoremus/5calls-react-port/blob/master/README.md), the Create React App (CRA) utility was used to jump start development. This hides Webpack configuration from the user. At some point we might want to expose the configuration using the CRA eject feature.

What follows is a listing of known TODOs (~~Strikethrough~~ items have been assigned to an issue in the react-dev repo):
* ~~Implement internationalization (i18n) - i18n key values have been put in code comments to aid this task~~ react-dev #6
* ~~Implement `/issue/:id` route to a Call Page with the issue specified by the id~~ react-dev #3
* ~~Implement a Local Storage service and use it to persist state~~ react-dev #4
* ~~Implement [coordination of Location and Issue/Contact lookups](https://github.com/5calls/5calls/wiki/Location-and-User-Contact-Coordination)~~ react-dev #10
  * ~~Implement geolocation using ipinfo.io and the browser API~~
* ~~Implement unit test examples as a reference implementation~~ react-dev #11
* Post issue outcomes to Go back-end upon issue completion
* Implement More Issues/Categories views
* Implement User Stats component and Impact page
* Implement issues link and format script in Script component
* Implement integration test examples using a mock back end as a reference implementation
* Adapt end-to-end tests from Choo repository
* Implement Town Hall component and incorporate into Done page
* Hide and show contact field office numbers using a link on Call page
* Add custom outcomes and trackers like what is being done with for Trumpcare (see PR #326)
* Upgrade to TypeScript 2.4 and use string-based enums for action types
* Implement error checking in many places including during geolocation
* Add i18n to FAQ page - not currently done in Choo version
* Fix numerous other things noted in TODO or FIXME comments in the code

And many other things I missed - additions to the list are welcome

Also, please voice any other ideas, comments or concerns below. Thanks, in advance.
<br/>Craig (cdoremus)
