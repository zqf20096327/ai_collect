# @zeldafan0225/ai_horde

A package to interact with the stable horde API.

## Table of contents

- [Overview](#overview)
- [Installation](#installation)
- [Usage](#usage)
- [Versions](#versions)
- [Bugs](#bugs)
- [Contributing](#contributing)
- [Publishing](#publishing)
- [License](#license)

## Overview

This package allows you to communicate with the [AI Horde](https://aihorde.net/) [API](https://aihorde.net/).

**Disclaimer:** this package and repository are in no way associated with the creators of AI Horde.

Features:

- Configurable caching
- Methods for all endpoints on the API V2
- Default token
- Types with comments and explanations (TS)

Features that are currently missing:

- Ratelimit bucket

## Installation

The package is published on npm as [`@zeldafan0225/ai_horde`](https://www.npmjs.com/package/@zeldafan0225/ai_horde). Node 18.0.0 or higher is required.

## Usage

The package exports the class `AIHorde` which includes basically everything you need. When using TypeScript you can also export types.
The package also exports constant values used in the hordes API request payloads.

```js
const { AIHorde } = require("@zeldafan0225/ai_horde");

/*
Create new instance of the ai_horde class to communicate with the rest API
You can configure which cache should contain the data for what time
You can also configure at what interval the cache is checking if there are any data that should be deleted

The class also takes a default token. This is helpful if you want to use this package only using your own token.
The token is not a required argument in any method.

A default API route is also in the contrictor for changing where the requests are directed to (e.g. when using a subdomain like https://test.aihorde.net)
*/
const ai_horde = new AIHorde({
  cache_interval: 1000 * 10,
  cache: {
    generations_check: 1000 * 30,
  },
  client_agent: "My-Project:v0.0.1:My-Contact"
});

// start the generation of an image with the given payload
const generation = await ai_horde.postAsyncImageGenerate({
  prompt: "The legend of Zelda",
});
console.log(generation);

// check the status of your generation using the generations id
const check = await ai_horde.getImageGenerationCheck(generation.id);
console.log(check);
```

See the [auto-generated docs](https://github.com/ZeldaFan0225/ai_horde/blob/main/docs/modules.md) for more info on methods and parameters.

## Versions

### Versions 6.0.0 and later

v6 focuses on API coverage, consistency, and cleanup.

- Minor breaking changes:
- Some method signatures got small adjustments for consistency.
- JSDoc/TypeDoc aligns with the current options; remove/adjust any usage of undocumented options.

Starting with Version 6.0.0 publishing is automatically done through a GitHub Action.

### Versions 5.0.0 and later

Version 5.0.0 introduces some breaking changes:

- Node 18.0.0 or higher is required
- The way some things are exported is changed

It also features an internal restructure to reduce complexity and improve performance.

## Bugs

To report bugs please [open an issue](https://github.com/ZeldaFan0225/ai_horde) on GitHub.

## Contributing

Contributions are welcome. You can contribute by forking this repository, updating or adding and then creating a pull request.
You can contribute by adding new features, optimizing the currently existing code, adding examples or anything else that is missing.

## Publishing

Releases are published to npm automatically when a GitHub Release is published.

- Tag format: either `vX.Y.Z` or `X.Y.Z` (e.g. `v6.0.1`)
- The workflow checks out the release tag, sets the package version from the tag, builds, and runs `npm publish --provenance`
- After a successful publish, the workflow syncs `package.json` and `package-lock.json` on the default branch to the new version
- Maintainers: add an npm Automation Token as the repo secret `NPM_TOKEN`

Steps to publish a new version (maintainers only):

1. Update changelog and code as needed
2. Create a GitHub Release and set the tag to the new version (e.g. `v6.0.1`), then publish the release

### Provenance / Attestations

The publish workflow uses GitHub OIDC to request an ID token and publishes with `--provenance`. On npm, this shows the "Provenance" badge on the package/version page. Consumers can verify the package was built in this repository's CI and matches the published tarball.

## License

MIT. See [LICENSE](LICENSE).
