## Proposed Component and Folder Structure for the React Upgrade

Top-level folders organized below the `app` root folder:
1. component - contain components, containers and pages, which are all technically React components. Subfolders are divided by pages.
2. redux - containing redux-related state-management code. Subfolders are created to hold a reducer, action creator and action type trio.
3. services - holds business services

A few of the components have been renamed to clarify their intent.

**@oderby does `/redux/callState` contain the issues state (issues/more issues loaded from backend)?**
**@cdoremus: this is being fleshed out in the Redux State Management document**
```
/app
  /component	
	  /home (aka main)
		- homePage 
		- homeContainer
		- why5calls (component) - renamed hypothesis
		- callcount (component)
	  /issues
		- issuesPage
		- issuesContainer
		- issues (component)
		- issuesList (component)
		- issuesListItem (component)
	  /location
		- locationContainer
		- locationHeader (component) - renamed issuesHeader
		- location (component) - renamed issuesLocation
	  /moreIssues
		- moreIssuesPage
		- moreIssuesContainer
		- moreIssues (component) - renamed issuesInactive
		- moreIssuesList (component) - renamed issuesListInactive
	  /call
		- callPage
		- callContainer	
		- call (component)
		- contact (component)
		- noContact (component)
		- script (component)
		- scriptFormat (component)
		- scriptLine (component)
		- outcomes (component)
	  /impact
		- impactPage
		- impact (component)
		- impactResult (component)
		- impactTotal (component)
	  /about
		- aboutPage
		- about (component)
	  /done
		- donePage
		- doneContainer
		- done (component)
	  /faq
		- faqPage
		- faq (component)
	  /shared (shared components)
		- layout (parent component) - holds header, footer and sidebar components
		- sidebar (component) - holds issues and location components
		- footer (component)
		- header (component) - new
		- content (component)
		- promote (component)

  /redux (each subfolder contains an action creator, reducer and action type file)
    /remoteData
    /reportData
    /locationInfo
    /locationProcessing
    /userStats
    /callState

  /services
    - apiServices
    - {other business services}
```
