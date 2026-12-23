# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased](https://git.d3data.de/D3Public/oxtotp/compare/3.1.0.0...rel_3.x)

## [3.1.0.0](https://git.d3data.de/D3Public/oxtotp/compare/3.0.0.0...3.1.0.0) - 2026-12-23
### Added
- installable in OXID eShop 7.6
### Changed
- require PHP 8.1 or later to match OTPHP v11
### Fixed
- require matching admin authentication markers and atomically prevent reuse of TOTP and backup codes, including at TOTP period boundaries
- count failed OTP attempts atomically
- pass the account settings script to Twig's script helper as a string

## [3.0.0.0](https://git.d3data.de/D3Public/oxtotp/compare/2.1.1.0...3.0.0.0) - 2026-06-11
### Added
- installable in OXID eShop 7.0 to 7.5
- Twig-based template support (Apex theme)
- replay protection
- brute force protection
### Changed
- use separated session variable names between front and backend
- use a generated master key instead of a static one
- use hardened backup codes (former (old style) codes keep working until they are used or resetted)
### Removed
- support for OXID eShop < 7
- support for Smarty-based templates

## [2.1.1.0](https://git.d3data.de/D3Public/oxtotp/compare/2.1.0.0...2.1.1.0) - 2023-09-07
### Added
- installable in OXID 6.5.2 + 6.5.3
### Changed
- product logo

## [2.1.0.0](https://git.d3data.de/D3Public/oxtotp/compare/2.0.0.1...2.1.0.0) - 2023-02-18
### Added
- add compatibility to the D3 Webauthn plugin
- installable in OXID 6.5.1

## [2.0.0.1](https://git.d3data.de/D3Public/oxtotp/compare/2.0.0.0...2.0.0.1) - 2022-11-09
### Fixed
- Further protection of the login

## [2.0.0.0](https://git.d3data.de/D3Public/oxtotp/compare/1.1.0.0...2.0.0.0) - 2022-09-30
### Added
- installable in OXID 6.3 to 6.5
- tests completed
### Removed
- support for OXID < 6.3

## [1.1.0.0](https://git.d3data.de/D3Public/oxtotp/compare/1.0.0.0...1.1.0.0) - 2022-09-30
### Added
- installable in OXID 6.0 to 6.2
- mandatory 2FA use for all admin accounts

## [1.0.0.0](https://git.d3data.de/D3Public/oxtotp/releases/tag/1.0.0.0) - 2019-08-19
### Added
- 2-factor authentication for logins in front- and backend in addition to username and password
- Activation and setup are possible in the front and back end
- Authentication is shown for user accounts that have this enabled - otherwise the usual default login.
- Access can be set up in the Auth app by scannable QR code or copyable character string
- Validation of one-time passwords and generation of QR codes are only carried out within the shop - no communication to the outside is necessary
- static backup codes also allow (limited) login without access to the generation tool
