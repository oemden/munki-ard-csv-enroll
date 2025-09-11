# Changelog

All notable changes to this project will be documented in this file.

## [1.8.4] - 2025-09-11

### Added
- Extract AdditionalHttpHeaders from munki's MDM profile to avoid hardcoding credentials
- Use Cloudflare Token (id, secret) to not rely on Warp status - better suited for silent usage
- Profile validation with explicit failure when profile extraction is enabled but profile is missing
- Clear separation between hardcoded headers and profile-extracted headers

### Changed
- Refactored `munki_CheckProfile()` function to only check profile existence
- Refactored `munki_extract_httpHeaders()` function with clearer logic flow
- Function name changed from `Cloudflare_Checked()` to `Cloudflare_Warp_Checked()` for clarity
- Headers are now explicitly reset when profile extraction is enabled to ensure no confusion about credential source
- Variable renamed from `AUTH` to `munki_http_basic_auth` for better clarity

### Improved
- Better error messages when munki profile is missing - includes instructions to fix configuration
- Enhanced user feedback with more granular echo statements for troubleshooting
- More predictable behavior with fail-fast approach when configuration is invalid

## [1.8.2] - 2025-06-15

### Added
- Cloudflare Zero Trust support for munki repositories behind Cloudflare Access
- Cloudflare Access Token authentication (Client ID and Secret)
- Cloudflare WARP status checking functionality
- Cloudflare WARP profile validation
- Support for multiple AdditionalHttpHeaders using arrays

### Changed
- Enroll file renamed from `index.php` to `enroll.php`
- Enhanced HTTP headers handling with array support
- Improved curl wrapper function for headers management

### Removed
- Error reporting from index.php for cleaner operation

## [Previous Versions] - 2019-2024

### Added
- CSV file source flexibility: HTTP download vs USB key option
- Support for USB-based CSV file deployment
- Fine-tuned CSV file retrieval methods
- Support for MDM, DeployStudio, postinstall script, and munki nopkg deployments

### Infrastructure
- GitHub publishing preparation and setup

### Bug Fixes
- Various curl command path corrections
- Multiple minor fixes and code improvements