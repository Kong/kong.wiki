## Unreleased (master) - 0.10.3

### Added

- TLS connections are given stronger default configurations,
  including the `ssl_prefer_server_ciphers on` directive, and
  configurable TLS ciphers, based on the Mozilla recommended
  TLS ciphers list.
  [#2555](https://github.com/Mashape/kong/pull/2555)
- Kong can now define the `proxy_ssl_certificate` and
  `proxy_ssl_certificate_key directives`.
  [#2556](https://github.com/Mashape/kong/pull/2556)
- Proxy and Admin API access and error log paths are now configurable,
  including the ability to disable writing access logs entirely.
  [#2552](https://github.com/Mashape/kong/pull/2552).

- Plugins:
  - Logging plugins: The produced logs include a new `tries`
    field which contains, which includes the upstream
    connection successes and failures of the load-balancer.
    [#2429](https://github.com/Mashape/kong/pull/2429)
  - key-auth: Credentials can now be sent in the request body.
    [#2493](https://github.com/Mashape/kong/pull/2493)
  - cors: Origins can now be defined as regular expressions.
    [#2482](https://github.com/Mashape/kong/pull/2482)

### Fixed

- APIs matching: prioritize APIs with longer `uris` when said
  APIs also define `hosts` and/or `methods` as well. Thanks
  [@leonzz](https://github.com/leonzz) for the patch.
  [#2523](https://github.com/Mashape/kong/pull/2523)
- SSL connections to Cassandra can now properly verify the 
  certificate in use (when `cassandra_ssl_verify` is enabled).
  [#2531](https://github.com/Mashape/kong/pull/2531)
- Plugins
  - All authentication plugins don't throw an error anymore when
    invalid credentials are given and the `anonymous` user isn't
    configured.
    [#2508](https://github.com/Mashape/kong/pull/2508)
  - rate-limiting: Effectively use the desired Redis database when
    the `redis` policy is in use and the `config.redis_database`
    property is set.
    [#2481](https://github.com/Mashape/kong/pull/2481)
  - cors: The regression introduced in 0.10.1 regarding not
    sending the `*` wildcard when `conf.origin` was not specified
    has been fixed.
    [#2518](https://github.com/Mashape/kong/pull/2518)
  - oauth2: properly check the client application ownership of a
    token before refreshing it.
    [#2461](https://github.com/Mashape/kong/pull/2461)
  