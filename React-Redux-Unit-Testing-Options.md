## React-Redux Unit Testing Options (work-in-progress)

This page is to discuss the unit testing options for a React-Redux application.

### Jest

Jest -- created by the React team at Facebook -- appears to be the unit testing library of choice these days for React-Redux applications. It's most attractive features are:
* Minimal configuration
* Fast - tests are run in parallel
* Built-in code coverage measurement
* Built-in assertion library
* Built-in mocking API
* Easy snapshot testing

### Enzyme

Enzyme -- created by Airbnb -- is a JavaScript testing utility for React applications. It contains helpers to  manipulate, and traverse a React Components' output using an API modeled on JQuery. 

Unlike all-in-one framework like Jest, Enzyme is designed to work with a number of assertion libraries and test runners. Mocha and Chai are commonly used with Enzyme and it has the capability to work with Karma to do in-browser testing.


