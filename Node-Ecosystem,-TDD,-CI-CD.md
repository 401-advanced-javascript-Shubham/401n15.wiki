https://jestjs.io/docs/en/getting-started
https://docs.npmjs.com/getting-started/what-is-npm
https://docs.npmjs.com/
https://jestjs.io/docs/en/getting-started

File Naming Rules

Use lowercase for all code file names.
Use kabob-case (“-“ separated words) for all code filenames with multiple “words”.
If you are forcing a file to be first or last in a listing or are calling out importance, it is standard to capitalize the entire filename.

NodeJS
NodeJS is an open source framework for writing Javascript on your operating system. It is compromised of the V8 Javascript runtime and the NodeAPIs.NodeJS uses an event loop driven and non-blocking architecture - this enables NodeJS to have very low overhead when it is not running.

package.json
The package.json file is used to describe and configure a NodeJS package. The only two fields that are required by a package.json are name and version but we often use npm init or npm init -y to automate the creation of this file. 

Semantic Versioning
 Semantic versioning describes how to manage version changes to a software product.

CommonJS modules
NodeJS supports CommonJS modules. These modules enables developers with the ability to organize their code into small files that define specific functionality. 

Test Driven Development
Test driven development (TDD) is a methodology for writing code. It relies on a very short development cycle, which means that it expects developers to create small and testable features.


Running Tests
Install jest and eslint as dependencies
Install a valid .eslintrc.json file in your project
Edit your package.json to include test commands (see below)
Run npm test in your project to run your test suite
Run npm run test-watch in your project to continually test your code as you develop.

Continuous Integration
Continuous Integration (CI) is the process of regularly merging individually developed features of code into a shared repository as frequently as they are made.
Continuous Delivery
Continuous Delivery (CD) is the process of deploying software in short cycles by ensuring that software can be deployed at any time.

Github Actions
Github Actions is a hosted and distributed continuous integration service (CI) that is most often used to build and test software projects hosted on GitHub.

Actions are configured by adding a rules file (.yml formatted) in a folder named .github/workspaces in the root directory of the repository.