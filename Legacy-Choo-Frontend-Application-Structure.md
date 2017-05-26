## Legacy Choo application structure with parent/child component relationships

This page outlines the folder, container and component structures of the legacy Choo web application (on May 1, 2017). It will provide information to guide the React upgrade.

Main Page (mainView)
-----------------------------
Page Left Side
```
- sidebar - container for left side of page
  - issues - container for issues
    - issuesHeader - inside issues; holds issuesLocation
      - issuesLocation - location lookup
    - issuesList - list of issues inside issues
      - issuesListItem
```
Page Right Side
```
- content - container for right side of page
  - hypothesis - welcome/home page shown on first page load
    - promote - twitter/facebook links and other promo material
    - callcount - call total
  - call - container holding selected issue's call-related data when an issue is selected
    - contact - current contact's data
    (- noContact - if no contact; happens initially with a split district or when location lookup is not completed)
    - script - call script
      - scriptFormat - interpolated script
        - scriptLine - individual script lines
    - outcomes - call buttons
```
More Issues Page (issuesView)
-----------------------------
Page Left Side
```
- holds sidebar with same content as on Main Page
```
Page Right Side
```
- issuesInactive - 'more issue' page - child of call container
  - issuesListInactive
```
Impact Page (impactView) - from Impact footer link
-----------------------------
Page Left Side
```
- holds sidebar with same content as on Main Page
```
Page Right Side
```
- impact - shows impact of calls made
```
Page Footer - bottom of all pages
-----------------------------
```
- footer component
```
Other Pages
-----------------------------
```
About Page (aboutView)
- about component
FAQ Page (faqView)
- faq component
Done Page (doneView) - shown when all contacts made for an issue
- done component
```
Utilities
-----------------------------
```
- localization - i18n
- localstorage - browser local storage
- scrollIntoView - scrolls page to top
- translation - i18n
```
Routes
-----------------------------
```
  / -> ./pages/mainView.js (hypothesis component on right side of page)
  /issue -> ./pages/mainView.js (call component on right side of page)
    :issueid -> ./pages/mainView.js
  /done -> ./pages/doneView.js
    :issueid -> ./pages/doneView.js (issue id used in twitter and facebook share)
  /about -> ./pages/aboutView.js
  /impact -> ./pages/impactView.js
  /more -> ./pages/issuesView.js
  /faq -> ./pages/faqView.js
```