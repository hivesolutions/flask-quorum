# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

*

### Changed

* Python 3.13, 3.14 and 3.15 in the continuous integration pipeline
* Titles in the steps of the CI workflows
* Line endings of the files normalized to LF

### Fixed

*

## [0.8.9] - 2026-11-15

### Changed

* Skipped MongoDB tests in CI for Python images whose base system no longer receives updates

### Fixed

* Cast `FORCE_SSL` configuration value to `bool` so string env values (e.g. `"False"`) are interpreted correctly
* Daily, hourly and per minute scheduled work skipping the current slot when started before it - [#6](https://github.com/hivesolutions/flask-quorum/issues/6)

## [0.8.8] - 2026-04-08

### Added

* TRACE log level and `patch_logging()` for fine-grained protocol-level debugging
* Support for `conf_override()` context manager to temporarily override configuration values
* Docstring documentation for `xlsx_to_map` function
* Unit tests for `xlsx_raw` function in formats module

### Changed

* Improved integer/float detection in `xlsx_raw` using modulo operator
* Improved test coverage and structure

### Fixed

* Added `close()` method to `DataAdapter` and `TinyAdapter` to properly release database resources

## [0.8.7] - 2025-11-14

### Added

* Support for retro compatibility in `session_cookie_name` attribute

## [0.8.6] - 2025-07-20

### Changed

* Logging methods better handle conditional formatting

## [0.8.5] - 2025-07-20

### Added

* Support for `description` in task creation

## [0.8.4] - 2025-03-15

### Added

* Support for loading of `.env` files
* Support for `save()` and `open()` methods in `File` class

### Fixed

* Warning on regex compilation
* jinja2 compatibility issues

## [0.8.3] - 2024-04-05

### Changed

* Made code compliant with `black`

## [0.8.2] - 2023-08-09

### Added

* Support for multiple items in the `sort` field
* Support for `id` as a fallback secondary sorter

### Changed

* Structure of the ReadTheDocs configuration

## [0.8.1] - 2023-05-14

### Fixed

* Incompatibilities with Flask 2.3+ - [#1](https://github.com/hivesolutions/flask-quorum/issues/1)

## [0.8.0] - 2023-01-06

### Added

* Support for the `basic_auth()` method
* Support for the `date.py` module and the `format_delta` function

### Changed

* Renamed repository to `flask-quorum`

## [0.7.0] - 2022-02-04

### Fixed

* Safer check for integer value in Excel

## [0.6.4] - 2021-12-18

### Fixed

* Support for `count_documents` in `PyMongo>=4`

## [0.6.3] - 2021-12-01

### Fixed

* PyMongo version number split operation

## [0.6.2] - 2021-07-31

### Fixed

* Made client side sessions more stable, by patching some global session related configurations

## [0.6.1] - 2021-07-31

### Added

* Support for version printing at startup
