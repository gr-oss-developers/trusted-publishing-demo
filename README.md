# trusted-publishing-demo

Throwaway package to validate the npm **trusted publishing (OIDC)** flow end-to-end
before applying it to real packages.

## Flow under test
1. Bootstrap the first version with a local `npm publish` (npm has no pre-registration).
2. Configure a Trusted Publisher on npmjs.com pointing at this repo's `publish.yml`.
3. Cut a GitHub Release -> `publish.yml` publishes via OIDC with automatic provenance, no token.
