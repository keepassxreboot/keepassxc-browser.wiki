[Permissions Policy](https://www.w3.org/TR/permissions-policy/) feature is still experimental, and is not supported by default in Firefox.
Some sites already impelement this, and it is used when creating or authenticating passkeys:

- https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Permissions-Policy/publickey-credentials-create
- https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Permissions-Policy/publickey-credentials-get

The experimental API is enabled by default in Chrome and Edge (and possible variants). The API has various non-standard or experimental features. See https://developer.mozilla.org/en-US/docs/Web/API/Permissions_API for the listing.

To enable Permissions Policy in Firefox, go to `about:config` and enable the boolean option:

- Firefox 157 and older: `dom.security.featurePolicy.webidl.enabled`
- Firefox 158 and newer: `dom.security.permissionsPolicy.webidl.enabled`