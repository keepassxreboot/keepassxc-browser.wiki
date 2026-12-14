[Permissions Policy](https://www.w3.org/TR/permissions-policy/) ([From MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Permissions_Policy)) feature is still experimental, and is not supported by default in Firefox.
Some sites already impelement this, and it is used when creating or authenticating passkeys:

- https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Permissions-Policy/publickey-credentials-create
- https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Permissions-Policy/publickey-credentials-get

The experimental feature is enabled by default in Chrome and Edge (and possible variants). Permissions Policy allows a server to set whether a feature can be used in a particular document (or embedded `<frame>`s within it). These are referred to as policy-controlled features — see the [list of Permissions Policy directives](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Permissions-Policy#directives).

To enable Permissions Policy in Firefox, go to `about:config` and enable the boolean option:

- Firefox 157 and older: `dom.security.featurePolicy.webidl.enabled`
- Firefox 158 and newer: `dom.security.permissionsPolicy.webidl.enabled`