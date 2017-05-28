## React-Redux Unit Testing Options (work-in-progress)

This page is to discuss the unit testing options and consideration for a React-Redux application built with TypeScript.

### Jest

Jest -- created by the React team at Facebook -- appears to be the fast-track unit testing library these days for React-Redux applications. It's most attractive features are:
* Minimal configuration - works out-of-the box with an app created with create-react-app
* Fast - tests are run in parallel
* Built-in code coverage measurement
* Built-in assertion library
* Built-in mocking API
* Easy snapshot testing to assert component rendering

A `TestUtils` utility in the `react-dom` library is often paired with Jest to assert component behaviors. Another test utility used with Jest is Enzyme that is described below.

### Enzyme

Enzyme -- created by Airbnb -- is a JavaScript testing utility for React applications. It contains helpers to  manipulate, and traverse a React Components' output using an API modeled on JQuery. 

Unlike all-in-one framework like Jest, Enzyme is designed to work with a number of assertion libraries and test runners. Mocha and Chai are commonly used with Enzyme.

In addition, as stated above, Enzyme works with Jest and provides an more concise API than `TestUtils`.

Enzyme can also work with Karma, which provides an in-browser testing option, one that has a configuration burden. You cannot mix Jest with this option since Jest relies on a mocked version of the DOM called `jsdom` and is not designed to work in a real browser.

### Available TypeScript Type Definitions

Unit testing library APIs can be complex, so it is advantageous to use TypeScript type definitions to facilitate IDE code completion. This section will examine the availability of type definitions for the React-Redux unit testing libraries and helper utilities under consideration.

