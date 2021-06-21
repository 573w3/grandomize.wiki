Node application written with CommonJS modules and no dependencies. 

## Repository

Version controlled with Git in [GitHub](https://github.com/573w3/grandomize). 

## Build

Run `npm run build` to create the _dist_ folder and make an _npm publish_ dry run. 

## Deploy

Requires authenticated user for the [NPM package](https://www.npmjs.com/package/grandomize). Recommended way is adding an authentication token `//registry.npmjs.org/:_authToken={TOKEN}` in an _.npmrc_ file.

Run `npm publish`. 

## Test

Uses Jest. Consult the [list of expect functions](https://jestjs.io/docs/expect) when writing tests.

There are unit tests and tests that print to the console for ocular inspection. 

Use `npm run test:jest` to run unit tests, `npm run test:visual` for the visual tests or `npm run test` to execute them both.
