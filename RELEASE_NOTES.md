# Release Notes

## 2.0.1

- Updated Sentry Cocoa from 9.19.0 to the stable 9.30.3 release, signed with a
  replacement Apple certificate, to restore Xcode builds and archives after
  Sentry revoked its previous certificate.
- Kept the error-handling and provider APIs unchanged.

## 2.0.0

- Changed `ErrorHandling.Business.Effect.identifyClient(accountId:)` from
  `UUID?` to `String?`.
- Changed `ErrorHandling.Business.Provider.identifyClient(appInstanceId:accountId:)`
  to accept string account ids.
- Updated `ReluxSentryProvider` to pass the string account id directly to Sentry
  scope tags and context.

This is a source-breaking release for callers and provider implementations that
used the old UUID account id contract.

## 1.0.0

- Initial public release with `ReluxErrHandling` abstraction and
  `ReluxSentryProvider` implementation.
