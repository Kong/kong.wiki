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

---

## Unreleased (next) - 0.11rc1

### Changed

- :warning: Serf is **not** a dependency anymore. Kong nodes now handle
  cache invalidation events via a built-in database polling mechanism.
  See the new "Datastore Cache" section of the configuration file which
  contains 3 new properties to configure this behavior. If you use Cassandra,
  you must pay a particular attention to the `db_update_propagation` setting,
  as you should not use the default value of `0`.
  [#2561](https://github.com/Mashape/kong/pull/2561)
- :warning: Previously, the `X-Forwarded-*` and `X-Real-IP` were trusted from
  any client by default, and forwarded upstream. With the introduction of the
  new `trusted_ips` property (see the below "Added" section), and to enforce
  best security practices, Kong *does not* trust any client IP address by
  default anymore. This will make Kong *not* forward incoming `X-Forwarded-*`
  headers if not coming from configured, trusted IP addresses blocks. See the
  `trusted_ips` property introduced in this release in the
  [0.10 Configuration reference](https://getkong.org/docs/0.10.x/configuration/)
  , or read the [0.10 Proxy reference](https://getkong.org/docs/0.10.x/proxy/).
- The DNS resolver now honours the `search` and `ndots` configuration options
  from the `resolv.conf`.
  [#2425](https://github.com/Mashape/kong/issues/2425)
- Admin API:
  - :warning: The Admin API's `/status` endpoint does no return a count of
    database entities in the `database.*` properties anymore. Instead, we now
    return a `database.reachable` value, which is a boolean indicating whether
    Kong can connect to the database or not. However, this boolean does not infer
    the health of the database itself, only its reachability by Kong.
    [#2567](https://github.com/Mashape/kong/pull/2567)
- Plugins:
  - jwt: Remove the unique constraint on JWT secrets. You can now share the
  same secret among several Consumers.
  [#2548](https://github.com/Mashape/kong/pull/2548)
  - hmac: Validate the client-provided SHA-256 of the request body. Thanks
    [@vaibhavatul47](https://github.com/vaibhavatul47) for the contribution!
    [#2419](https://github.com/Mashape/kong/pull/2419)

### Added

- Kong now forwards new headers to your upstream services: `X-Forwarded-Host`,
  `X-Forwarded-Port`, and `X-Forwarded-Proto`.
  [#2236](https://github.com/Mashape/kong/pull/2236)
- A new `trusted_ips` configuration property allows you to define a list of
  trusted IP addresses blocks that are known to send trusted `X-Forwarded-*`
  headers. Requests from trusted IPs will make Kong forward those headers
  upstream. Requests from non-trusted IP addresses will make Kong override the
  `X-Forwarded-*` headers with its own values. In addition, this property also
  sets the ngx_http_realip_module `set_real_ip_from` directive(s), which makes
  Kong trust the incoming `X-Real-IP` header as well, which is used for
  operations such as rate-limiting by IP address, and that Kong forwards
  upstream as well.
  [#2236](https://github.com/Mashape/kong/pull/2236)
- You can now configure the ngx_http_realip_module from the Kong configuration.
  In addition to `trusted_ips` which sets the `set_real_ip_from` directives(s),
  two new properties, `real_ip_header` and `real_ip_recursive` allow you to
  configure the ngx_http_realip_module directives bearing the same name.
  [#2236](https://github.com/Mashape/kong/pull/2236)
- Support for the PROXY protocol. If the new `real_ip_header` configuration
  property is set to `real_ip_header = proxy_protocol`, then Kong will append
  the `proxy_protocol` parameter to the Nginx `listen` directive of the Kong
  proxy port.
  [#2236](https://github.com/Mashape/kong/pull/2236)
- Plugins:
  - rate-limiting/response-ratelimiting: Optionally hide informative response
    headers.
    [#2087](https://github.com/Mashape/kong/pull/2087)
  - The endpoint `/apis/:api_name_or_id/plugins/:plugin_name_or_id` now accepts
    the plugin name as well for the last parameter.
    [#2252](https://github.com/Mashape/kong/pull/2252)