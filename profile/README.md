# TS Series

TS Series is a collection of small, focused TypeScript libraries and command-line tools.

All code is written in modern JavaScript with static types, using native ES modules exclusively and no compatibility layers for older environments.


## Libraries

Most of the libraries are designed to be platform-independent, keep their dependencies to a minimum, and follow a consistent design, so they can be combined freely or used on their own.

### Server

| Library | Description |
| ------- | ----------- |
| [factories](https://github.com/ts-series/factories) | Declarative composition and generation of static HTML on the server |
| [lite-client](https://github.com/ts-series/lite-client) | Driver-agnostic SQLite ORM with type-safe queries that stay close to SQL |
| [app-server](https://github.com/ts-series/app-server) | Hono extension for easier routing, partial loading and serving TS client modules without a build step |

### Browser

| Library | Description |
| ------- | ----------- |
| [dom-factories](https://github.com/ts-series/dom-factories) | Factory functions for creating and composing HTML elements in the browser |

### Universal

| Library | Description |
| ------- | ----------- |
| [settings](https://github.com/ts-series/settings) | YAML settings and translations, loaded at runtime or generated as typed code |
| [specs](https://github.com/ts-series/specs) | Checking, converting and serializing values based on a single specification |
| [case](https://github.com/ts-series/case) | Conversion between casing styles for identifiers and text |
| [hashing](https://github.com/ts-series/hashing) | Fast, allocation-free MurmurHash3 implementation |


## Tools

| Tool | Package | Description |
| ---- | ------- | ----------- |
| sgen | [settings](https://github.com/ts-series/settings) | Generates typed code from YAML settings and translations |
| smake | [smake](https://github.com/ts-series/smake) | Builds SQLite databases and the matching LiteClient ORM classes from source files |


## Installation

Every package is published to the official npm registry under the `@ts-series` scope, for instance:

```bash
pnpm install @ts-series/lite-client
```

### Runtime

TS Series supports Node.js only, with every package distributed through npm. Earlier versions targeted Deno and remain on JSR, but they are no longer updated since the official development of Deno has been discontinued. Committing to a single runtime and registry keeps the release pipelines simple.


## Licensing

All software is dual licensed and available under both 0BSD and Apache License 2.0. Contributions fall under the same terms, including a patent license, as described in [CONTRIBUTING.md](https://github.com/ts-series/.github/blob/main/CONTRIBUTING.md).


## Security

Most supply chain risks in the Node.js ecosystem come from deep dependency trees, because a single compromised package can reach every project that uses it. TS Series avoids this by keeping every library simple and, wherever possible, free of dependencies. Where a dependency is unavoidable, it has no dependencies itself and builds on web standards. The code in a project therefore stays small and easy to audit, which makes the libraries suitable for security-critical areas.

### Reporting a Vulnerability

Vulnerabilities are reported privately using the "Report a vulnerability" button on the Security tab of the affected repository. Public issues are not suitable, as a publicly disclosed vulnerability can be exploited before a fix exists and before users have had time to update. Reports are acknowledged within 7 days.

### Supported Versions

Only the latest release of each library receives security fixes.


## Development in the Age of AI

Within TS Series, large language models serve as auxiliary tools rather than replacements for software engineering. Operating purely on probabilities, LLMs lack the comprehension and creative judgment needed to devise clean, original solutions. Consequently, design and implementation remain human work, with AI limited to code discussions, general assistance and documentation updates.


## Joining TS Series

Developers of TypeScript libraries or tools for Node.js are invited to continue their projects under the TS Series brand within the `@ts-series` npm scope.

Submitted projects are thoroughly checked for AI slop, characterized by unnecessary complexity, general code bloat, and a lack of clear design or direction. The use of AI tools is no obstacle, but ill-considered projects will be rejected. The decisive factor remains a well-designed, cleanly implemented architecture following the above principles, including minimal dependencies and 0BSD/Apache 2.0 dual licensing.

If you are interested, [get in touch](mailto:ts-series@rippin.org) with a link to your repository and a short description of the project.
