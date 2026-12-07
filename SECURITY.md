# Credential handling

The 7 December 2026 repository review found a Firebase web API configuration in
historical `frontend/public/firebase-config.js` and its built copy, and Firebase
Storage download-token URLs in a historical `__reviews.json` export. These files
are absent from the current branch but remain in Git history.

A Firebase web API key identifies a project and is normally visible in browser
applications. Its presence is not equivalent to a service-account/private key.
An administrator should still check API restrictions, Firebase Security Rules and
App Check for project `luggo-61d19`. No administrative access was available during
the review to verify those controls.

A Firebase Storage download token is a bearer link. If the referenced objects are
intended to be private, revoke/regenerate their download tokens in Firebase and
update authorized consumers. Deleting a repository file does not revoke a token.
Do not export user data or token-bearing download URLs into Git.

`python3 scripts/check-secrets.py` runs in CI and checks tracked source for literal
cloud credentials, private keys and administrative tokens without printing their
values. This is a targeted prevention check, not a full audit of backend access
rules, hosted secrets, GitHub comments, forks or deployment settings.
