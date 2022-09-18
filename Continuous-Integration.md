# Introduction
In order to verify that pull requests and new features do not break the portfolio, a Continuous Integration (CI) suite has been implemented on this repository.

# CI Setup
Using Github Actions, I was able to easily integrate a test suite into this Github repository. I did the following steps:
 - Click the `Actions` tab while in this repo
 - Create an `NPM` test action
 - Configure my tests such that they pass in [PR #43](https://github.com/strigiforme/portfolio/pull/43)

Now, the following is done for every Pull Request before it is merged:
 - Build the project
 - Run unit tests

This is done for multiple versions of Node (14, 16, 18)

# Test Framework
I am using the default testing framework for Angular, Jasmine. I am also using Karma as a test runner. I had to add a special configuration to make sure Karma does not try to open a web browser containing test results (this is the default behavior). I was able to do this in [PR #43](https://github.com/strigiforme/portfolio/pull/43) as well.