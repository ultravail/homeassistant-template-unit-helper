# Changelog

## [0.1.4](https://github.com/ultravail/homeassistant-template-unit-helper/compare/v0.1.3...v0.1.4) (2026-12-01)

### Bugfixes

* Fix compatibility with Home Assistant 2026.11
* Increase startup resilience

### Features

* Improve log messages so that problems in template sensors can be found easier

## [0.1.3](https://github.com/ultravail/homeassistant-template-unit-helper/compare/v0.1.2...v0.1.3) (2026-09-27)

### Bugfixes

* Template sensors load properly during Homeassistant startup

## [0.1.2](https://github.com/ultravail/homeassistant-template-unit-helper/compare/v0.1.1...v0.1.2) (2026-08-08)

### Features

* Helpers get a default value
* Helper `with_unit` converts to `target_unit` if specified
* State names doe not need to start with `states.` anymore

## [0.1.1](https://github.com/ultravail/homeassistant-template-unit-helper/compare/v0.1.0...v0.1.1) (2026-07-28)

### Internal

* Switch to ZIP release

## [0.1.0](https://github.com/ultravail/homeassistant-template-unit-helper/compare/v0.0.8...v0.1.0) (2026-07-28)

### Bugfixes

* Drop template into a safe fallback environment during startup

### Internal

* Use core's helpers for managing the TemplateEnvironment and template functions

## [0.0.8](https://github.com/ultravail/homeassistant-template-unit-helper/compare/v0.0.7...v0.0.8) (2026-02-13)

## [0.0.7](https://github.com/ultravail/homeassistant-template-unit-helper/compare/v0.0.6...v0.0.7) (2026-01-23)

## [0.0.6](https://github.com/ultravail/homeassistant-template-unit-helper/compare/v0.0.1...v0.0.6) (2025-10-23)

### Features

* Changed behavior of `with_unit` helper to be more intuitive
