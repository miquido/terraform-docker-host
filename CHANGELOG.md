# [2.7.0](https://gitlab.miquido.com/miquido/terraform/docker-host/compare/v2.6.0...v2.7.0) (2026-12-29)


### Features

* traefik_trusted_ips and traefik_rate_limit ([f99ee76](https://gitlab.miquido.com/miquido/terraform/docker-host/commit/f99ee7675d453e4a9235146e1c45aa7847cec053))

# [2.6.0](https://gitlab.miquido.com/miquido/terraform/docker-host/compare/v2.5.0...v2.6.0) (2026-12-28)


### Features

* the intervals of the host healthchecks are variables ([cb5da21](https://gitlab.miquido.com/miquido/terraform/docker-host/commit/cb5da2180990656bafe974ca5349ba3cf66bffff))


### Performance Improvements

* much less frequent healthchecks of the host services ([99eb570](https://gitlab.miquido.com/miquido/terraform/docker-host/commit/99eb5707186cd731340d7057e7f619c0862605ea))

# [2.5.0](https://gitlab.miquido.com/miquido/terraform/docker-host/compare/v2.4.1...v2.5.0) (2026-11-26)


### Features

* autoheal service on by default (still opt-in per container) ([6daa6eb](https://gitlab.miquido.com/miquido/terraform/docker-host/commit/6daa6eb918463c89937a671bfa23fa96f74da287))

## [2.4.1](https://gitlab.miquido.com/miquido/terraform/docker-host/compare/v2.4.0...v2.4.1) (2026-11-26)


### Bug Fixes

* docker-compose-runner v1.5.0 by default (rolls a failed deploy back to the last good one) ([4a020d6](https://gitlab.miquido.com/miquido/terraform/docker-host/commit/4a020d6c12ca55d3337fa5ecc5fd3e63de1ccaec))

# [2.4.0](https://gitlab.miquido.com/miquido/terraform/docker-host/compare/v2.3.0...v2.4.0) (2026-11-25)


### Features

* Docker log rotation by default (docker_log_driver, docker_log_opts) ([f04c424](https://gitlab.miquido.com/miquido/terraform/docker-host/commit/f04c424ff692e8dd473a8be971f8b0bfbdcaa2f3))

# [2.3.0](https://gitlab.miquido.com/miquido/terraform/docker-host/compare/v2.2.2...v2.3.0) (2026-11-24)


### Features

* Alloy forwards a curated Traefik metric set at 60s by default ([9bcad9f](https://gitlab.miquido.com/miquido/terraform/docker-host/commit/9bcad9fed6b303feb20fa9c21b22404ed705b7b3))

## [2.2.2](https://gitlab.miquido.com/miquido/terraform/docker-host/compare/v2.2.1...v2.2.2) (2026-11-16)


### Bug Fixes

* pass AZURE_* variables to the pitr-restore helper containers ([eaddde0](https://gitlab.miquido.com/miquido/terraform/docker-host/commit/eaddde08bf393cc29b5d4cde78e25dc9d9b69cf7))

## [2.2.1](https://gitlab.miquido.com/miquido/terraform/docker-host/compare/v2.2.0...v2.2.1) (2026-11-06)


### Bug Fixes

* default docker-compose-runner to v1.4.2 (v1.4.0 rejects dotted group paths) ([43df53e](https://gitlab.miquido.com/miquido/terraform/docker-host/commit/43df53e64f63b005d0442bfcbc24439c289e9808))

# [2.2.0](https://gitlab.miquido.com/miquido/terraform/docker-host/compare/v2.1.0...v2.2.0) (2026-11-06)


### Features

* opt-in autoheal service (enable_autoheal, label autoheal=true) ([0630398](https://gitlab.miquido.com/miquido/terraform/docker-host/commit/0630398fd29c10f2058162ab92a47eb2e4cb659f))

# [2.1.0](https://gitlab.miquido.com/miquido/terraform/docker-host/compare/v2.0.1...v2.1.0) (2026-10-09)


### Features

* **mysql:** pitr-marker and marker:<name> for mysql-walg containers ([4317ac5](https://gitlab.miquido.com/miquido/terraform/docker-host/commit/4317ac56655327ee344010cc565505a2b831d2ea))
* pitr-marker, and marker:<name> as a pitr-restore target ([ca47253](https://gitlab.miquido.com/miquido/terraform/docker-host/commit/ca47253196d900a7dd1f4e7b1b2ef40c1421a1c9))

## [2.0.1](https://gitlab.miquido.com/miquido/terraform/docker-host/compare/v2.0.0...v2.0.1) (2026-10-07)


### Bug Fixes

* write walg.env as root:root and set the login user's group in runcmd ([f54b328](https://gitlab.miquido.com/miquido/terraform/docker-host/commit/f54b3280eb10ae6f44210c042a95950c0e34a26d))

# [2.0.0](https://gitlab.miquido.com/miquido/terraform/docker-host/compare/v1.4.2...v2.0.0) (2026-10-07)


* feat!: v2 — platform-neutral core with extension points, stable host paths, working scheduled backups ([83e4e02](https://gitlab.miquido.com/miquido/terraform/docker-host/commit/83e4e02ef24e4177a6d009ecb80bb23116c20d77))


### Bug Fixes

* review follow-ups — registry validation, pinned images, walg.env group, script hygiene ([d92928f](https://gitlab.miquido.com/miquido/terraform/docker-host/commit/d92928f9f2b2afbaf21fba1ac453da274c8617bf))


### BREAKING CHANGES

* the login user is ubuntu instead of dynamic (/home/ubuntu instead of /home/dynamic);
oidc_expected_subs is a list(string); cloudwatch_region and the CloudWatch agent moved out of the core
(use enable_traefik_metrics and the extra_* inputs in the platform wrapper); the nginx-static template
is rendered (nginx-static.conf.tftpl); passwd_hash is optional.

Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>

## [1.4.2](https://gitlab.miquido.com/miquido/terraform/docker-host/compare/v1.4.1...v1.4.2) (2026-08-20)


### Bug Fixes

* **cicd:** default validate-terraform ([eabb3fb](https://gitlab.miquido.com/miquido/terraform/docker-host/commit/eabb3fb1793119022442ee49eeffa420fa7eca92))

## [1.4.1](https://gitlab.miquido.com/miquido/terraform/docker-host/compare/v1.4.0...v1.4.1) (2026-08-20)


### Bug Fixes

* CICD ([52149a1](https://gitlab.miquido.com/miquido/terraform/docker-host/commit/52149a1c4c4bd742a97a8c03bb2b11fcce82447e))

# [1.1.0](https://gitlab.miquido.com/miquido/terraform/docker-host/compare/v1.0.0...v1.1.0) (2026-07-27)


### Features

* logs + static pages basic auth ([4da713d](https://gitlab.miquido.com/miquido/terraform/docker-host/commit/4da713d895c3ace742e6c957acfc2050e35059f9))

# 1.0.0 (2026-06-23)


### Bug Fixes

* README ([36118d2](https://gitlab.miquido.com/miquido/terraform/docker-host/commit/36118d21094057a613c61ded2b289a3a0e439e2a))


### Features

* metrics + resotre script ([483bcfd](https://gitlab.miquido.com/miquido/terraform/docker-host/commit/483bcfd19618636cff121bde49b74f98519cd52d))
* run prune on schedule ([eeb24f6](https://gitlab.miquido.com/miquido/terraform/docker-host/commit/eeb24f6e1f1ed0a236077a105bb79d945b5a6546))
* walg ([1e86dda](https://gitlab.miquido.com/miquido/terraform/docker-host/commit/1e86ddae891eddeffe3ea0921b1c084820b8ead7))
