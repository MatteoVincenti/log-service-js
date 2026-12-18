# Security

## Report a vulnerability

Use [Report a vulnerability](https://github.com/MatteoVincenti/log-service-js/security/advisories/new) in the Security tab. Only the maintainer reads it. Do not open a public issue.

Say which commit you use, what an attacker can do, and the smallest page that shows it. The project has one maintainer and cannot promise a response time.

## Supported versions

Only the current state of the default branch receives security fixes.

## In scope

- A logged message that runs code in the page or in the server that receives it.
- A provider that sends data somewhere the user of the library did not choose.
- A change of the bundle in `public/assets` that its source does not explain.

## Out of scope

- The demo pages and the local log server, which are for development only.
- Personal data in a message. The application that writes the message decides what it contains.
