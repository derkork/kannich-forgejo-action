# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.0] - 2026-12-17
### Changed
- The Kannich cache is now only saved when the run added or changed something in it. Runs that change nothing skip the upload, so the cache no longer stores a new, identical copy on every run.

## [1.0.0] - 2026-12-17
### Added
- Initial version.
