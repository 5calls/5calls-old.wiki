We’re tracking the status and current tasks on the web frontend and general backend

# Feature Priorities

A list of the tasks that we want to get done next. If someone is assigned a task, connect with them to see if they need help. If no one is listed and you’d like to start, ping me on Slack or comment here and we’ll get you set up.

## Frontend

- Decide what to do beyond choo v4 
  - https://github.com/5calls/5calls/issues/260


- Make the current location link/button more obvious that it can be changed by clicking on it 
  - https://github.com/5calls/5calls/issues/262


- Create a better FAQ / contact page on the site @Nick O
  - text for this page is in google docs
  - https://github.com/5calls/5calls/issues/234


- Link to town hall data after a user has completed a set of calls
  - https://github.com/5calls/5calls/issues/180


- Prefill certain data like location and contact name in the script
  - https://github.com/5calls/5calls/issues/85


- Support state pages (i.e. `ca.5calls.org` )
  - Generally the same as current pages with slight design tweaks for a state and a different issues endpoint

## Backend

- Publish a sitemap with active issue urls at `/sitemap.txt` @Nick O
  - https://github.com/5calls/5calls/issues/276


- Support for state pages
  - add some method (`state=ca`?) to request issues and contacts for a particular state
  - route these requests from a new airtable base id and cache them as they do now
  - the backend should support state-level contacts from google civic api
    - zipcode often doesn’t work here, we need more detailed data to get state reps frequently
  - we should move to a config file for setting up national and state-level airtable parameters rather than the current flags, this should make development slightly easier as well


- Filter contacts by democrats or republicans
  - https://github.com/5calls/5calls/issues/155


Backlog

Stuff we want to do but don’t have scheduled yet. You can propose to start one of these if it sounds interesting to you, but stuff in the priorities would be better.

Frontend

- Improve the `/more` page with better design and issue categories


- Report more stats on issues
  - How many calls have been made on this issue? Issue call goals?
  - How many calls have been made for this representative?


- Dead issue support
  - Show another page with dead issues
  - Show how your representative voted on this issue (if it got there)
  - Show “tracker” details, where it ended in the bill process

- Custom markup in scripts
  - Use markdown to include links and formatting for script text.

- Add an open-ended issue to the issue list where users can enter their own data
  - https://github.com/5calls/5calls/issues/89


- Stance support
  - Alternative scripts for determining stance information
  - Display Representative stance information

Backend

- Report more call stats
  - https://github.com/5calls/5calls/issues/269


- Support issue categories from airtable


- Stance support
  - Requesting stance information
  - Reporting stance information
