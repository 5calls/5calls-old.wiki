## React-Redux Unit Testing Options (work-in-progress)

This page is to discuss the unit testing options for a React-Redux application built with TypeScript.

There appears to be three major options to consider at this time:

1. ### Jest with Enzyme
Jest is the unit test option favored by Facebook and is built into `create-react-app`. It has grown in popularity in recent months after a major upgrade in 2016 (see [Jest in 2016 blog post](http://facebook.github.io/jest/blog/2016/12/15/2016-in-jest.html)). 

[Enzyme](http://airbnb.io/enzyme/) is often paired with Jest (and others -- see below) as it provides easy access to component props and state and its rendered DOM.

2. ### Mocha and Chai with Enzyme
This appears to be the most popular option with the React community at this time. It pairs the popular Mocha and Chai libraries with Enzyme for component props/state/DOM access.

3. ### Karma with Mocha/Chai/Enzyme _(TODO: Needs a proof-of-concept)_
This is the in-browser testing option. In-browser testing is not very popular in the React community as those kind of tests are thought to be an end-to-end testing concern. As a consequence, there isn't a lot of up-to-date documentations or examples showing how to setup this option.

------------------------------------------------------------
BACKGROUND NOTES TO BE REMOVED

**[Collection of React-Redux unit-test links](https://github.com/markerikson/react-redux-links/blob/master/react-redux-testing.md)**

### Jest

Jest -- created by the React team at Facebook -- appears to be the fast-track unit testing library these days for React-Redux applications. It's most attractive features are:
* Minimal configuration - works out-of-the box with an app created with create-react-app
* Jest automatically finds test files - no need for configuration
* Autosets NODE_ENV=test for all shells
* Fast - tests are run in parallel
* Built-in code coverage using Istanbul
* Built-in assertion library
* Built-in mocking API
* Easy snapshot testing to assert component rendering
* Redux Dev Tools auto-create Jest unit tests for reducers

A `TestUtils` utility in the `react-dom` library is often paired with Jest to assert component behaviors. Another test utility used with Jest is Enzyme that is described below.

### Enzyme

Enzyme -- created by Airbnb -- is a JavaScript testing utility for React applications. It contains helpers to  manipulate, and traverse a React Components' output using an API modeled on JQuery. 

Unlike all-in-one framework like Jest, Enzyme is designed to work with a number of assertion libraries and test runners. Mocha and Chai are commonly used with Enzyme.

In addition, as stated above, Enzyme works with Jest and provides an more concise API than `TestUtils`.

Enzyme can also work with Karma, which provides an in-browser testing option, one that has a configuration burden. You cannot mix Jest with this option since Jest relies on a mocked version of the DOM called `jsdom` and is not designed to work in a real browser.

### Available TypeScript Type Definitions

Unit testing library APIs can be complex, so it is advantageous to use TypeScript type definitions to facilitate IDE code completion. This section will examine the availability of type definitions for the React-Redux unit testing libraries and helper utilities under consideration.

