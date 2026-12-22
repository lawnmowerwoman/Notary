# Notary 2.3 - 1D48: Sunset

Stable Sunset release, without a beta suffix. Prepared December 22, 2026;
signed, notarized and stapled for distribution.

## Project Status

**Notary Version 2 is now in sunset.** Apfelwerk, as licensee, currently has no
plans for further development. Development could resume as Version 3 if there
is sufficient customer interest, but no such release is currently planned,
committed or scheduled.

Version 2.3 is intended to keep existing installations usable without local
App Token expiry disabling their existing licensed features. This is not a
promise of indefinite updates, support or compatibility with future macOS releases.

## Sunset Licensing

- Notary no longer rejects an otherwise valid signed App Token solely because
  its `validUntil` date has passed. This applies to the local token cache,
  validation of replacement tokens and the GUI's runner-validated feature view.
- The signed token and its original date are not modified. Existing feature
  flags remain authoritative; no additional features are granted automatically.
- Signature verification, trusted signing keys, token format/schema, product
  and issuer checks, Activation Code matching and `validFrom` remain enforced.
  Missing, tampered, untrusted or otherwise invalid tokens do not grant features.
- Licensing check-ins remain active. New validated tokens continue to replace
  the old token and its features; token-version rollback protection remains.
- Explicit server rejections remain effective and persist across restarts.
  An offline check-in failure does not undo a previously recorded rejection.
- A cached, otherwise valid token remains usable offline after expiry. This
  does not prevent the Licensing Service from rejecting a disabled or expired
  license when the client next makes contact.
- The shared AppTokenKit validator still enforces expiry by default for other
  consumers; the sunset policy is selected explicitly by Notary.

## Preserved Behavior

Local compliance checks and severity handling are unchanged. Jamf transport,
change detection, heartbeat and Last Contact reporting are unchanged. Existing
configuration, Activation Codes, tokens and feature flags are retained.

The integrated Reporter and Configurator remain available. Direct App Token
distribution remains supported; the previously discussed 2.3 deprecation is not
introduced by this sunset release. Standalone Admin/Reporter/Configurator and
Token Escrow Service development are parked and are not included.

## Important Limits

The current token has only one `validUntil`, already capped by the server's
token lifetime. Without changing the server, the client cannot distinguish
the refresh lifetime from the customer's underlying license end. The sunset
rule therefore ignores local date expiry completely; it is not a separate
extension to December 31, 2039. Server-side license dates and rejections still
apply when checking in. Updating customer license dates is a separate admin
task and is not performed by this installer.

A future server key rotation does not retroactively revoke a cached token.
New client trust rules require installation of an updated client. A potential
Version 3 does not automatically update Version 2 installations, and an offline
client cannot learn new server revocations.

The previously observed Security Agent timeouts remain a separate known issue;
the existing maximum one-hour last-PASS fallback is unchanged. This release
does not introduce parallel checking or new scheduling intervals.

## Upgrade and Distribution

Install `notary-2.3-1D48.pkg` over the existing deployment. No Licensing Service
update, configuration reset or re-enrollment is required for this client change.
Licensing network access remains HTTPS to `license.ministryofcode.de`.

The installer includes the full internal Report, Config and Transport
implementations. Public GitHub sources retain the dummy Reporter and Transporter;
confidential sources, private keys and production credentials are not published.

## Verification

Release-build App Token and Transport/Licensing regressions cover expiry-only
retention, strict validator defaults, invalid signatures/keys, product and
not-before checks, missing tokens, offline cache, 304 check-in, feature replacement,
GUI behavior and revocation surviving restart. Deployment regression tests are
also passed on the MacBook Pro.

The installer is Developer ID signed and accepted by Apple's notarization
service. The notarization ticket is stapled; ticket validation, installer
signature verification and Gatekeeper installation assessment passed.

SHA-256: `5c5ab97af76f0ceb75e4db4578a787157a399cc4a4988db8dc0cf92f1681709a`.
