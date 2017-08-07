## Unreleased (master) - 0.10.4

### Changed

- :warning: If you use a custom Nginx configuration template, you must update it
  to [add a new Nginx variable](https://github.com/Mashape/kong/commit/0010bce56279b61c98d824f17ca19e94a000c960#diff-0b2d338e3884d48c6adb1d956b3c07a0R111) 
  and [update the `proxy_pass` directive](https://github.com/Mashape/kong/commit/0010bce56279b61c98d824f17ca19e94a000c960#diff-0b2d338e3884d48c6adb1d956b3c07a0R132).
  This is to ensure transparent proxying of your clients URIs as described in the
  below "Fixed" section of this release's notes.
- The `.kong_env` file created by Kong is now written without world-read permissions.
  [#2611](https://github.com/Mashape/kong/pull/2611)
- The `data` response field of the `/upstreams/{upstream}/targets/active` Admin API
  endpoint now returns a list (`[]`) instead of an object (`{}`) when no active
  targets are present.[#2619](https://github.com/Mashape/kong/pull/2619)

### Added

- New `error_default_type` configuration property. This setting is to specify a
  MIME type that will be used as the error response body format when Nginx
  encounters an error, but no `Accept` header was present in the request.
  The default value is `text/plain` for backwards compatibility.
  Thanks [@therealgambo](https://github.com/therealgambo) for the contribution!
  [#2500](https://github.com/Mashape/kong/pull/2500)
- New configurable params to tune handling request body data via the `client_max_body_size`
  and `client_body_buffer_size` directives (mirroring their Nginx counterparts). Note these
  settings are only defined for proxy requests; request body handling in the Admin API
  remains unchanged. [#2602](https://github.com/Mashape/kong/pull/2602)
- Plugins:
  - aws-lambda: Define a custom response status when the upstream X-Amzn-Function-Error
    header is "Unhandled". Thanks [@erran](https://github.com/erran) for the contribution!
    [#2587](https://github.com/Mashape/kong/pull/2587)

### Fixed

- Properly strip the URI when an API has multiple `uris` and `strip_uri` is
  enabled.
  [#2582](https://github.com/Mashape/kong/pull/2582)
- Kong now ensures that your clients URIs are transparently proxied upstream.
  No percent-encoding/decoding or querystring stripping will occur anymore.
  [#2519](https://github.com/Mashape/kong/pull/2519)
- Plugins:
  - oauth2: When requesting a token from `/oauth2/token`, one can now pass the
  `client_id` as a request body parameter, while `client_id:client_secret` is
  passed via the Authorization header. This allows for better integration with
  some OAuth2 flows proposed out there, such as from Cloudflare Apps. Thanks
  [@cedum](https://github.com/cedum) for the patch!
  [#2577](https://github.com/Mashape/kong/pull/2577)
  - datadog: No longer fire a background timer event when no API was matched,
    a behavior which resulted the background thread aborting. Thanks
    [@kjsteuer](https://github.com/kjsteuer) for the contribution!
    [#2702](https://github.com/Mashape/kong/pull/2702)

---

## Unreleased (next) - 0.11rc2
