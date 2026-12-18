# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog][keep-changelog]
and this project adheres to [Semantic Versioning][semver].

## [Unreleased]

- Update Node, webpack & dependency versions

## [0.3.3] - 2026-12-18

### Fixed

- Allow composer/installers ^2.4. Versions below 2.4.0 are affected by a security advisory (GHSA-cq4x-wmwc-7frq), so Composer refuses to install them.

## [0.3.2] - 2024-09-12

- TMS-1063: Change post_date from 'created' to 'published_at'

## [0.3.1] - 2024-03-18

- TMS-1017: Add news image alt-text
- TMS-1018: Remove margin from paragraph-tags around images

## [0.3.0] - 2022-04-11

- PIEN-8157: PHP 8.1

## [0.2.2] - 2022-11-03

- PIEN-7780: Remove link manipulation when importing from Drupal, handle problem with styles.

## [0.2.1] - 2022-10-31

- PIEN-7776: Secure case where no anchor links exist in content.

## [0.2.0] - 2022-10-03

- PIEN-7627: Style fixes for extra paragraphs and line breaks inside Drupal content.
- PIEN-7627: Drupal import: handle <p> tags inside <a> tags, strip line breaks.

## [0.1.6] - 2022-09-20

- PIEN-7610: Fix category assigning, disable removing autop.

## [0.1.5] - 2022-08-23

- TMS-894: Fix composer

## [0.1.4] - 2022-06-29

- TMS-888: Tweak Drupal contact person styles

## [0.1.3] - 2022-06-21

### Changed

- Tweak Drupal styles

## [0.1.2] - 2022-05-31

### Changed

- Trailingslashit to api url

## [0.0.1] - 2021-01-01

### Added

- The first release version.

[keep-changelog]: http://keepachangelog.com/en/1.0.0/

[semver]: http://semver.org/spec/v2.0.0.html
