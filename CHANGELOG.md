# Changelog

## v4.1.0 (2026-04-14) — Security Release
- **SECURITY:** Fixed heap buffer overflow in `ParseIncludePath()` (LBK-SEC-2026-007, CVSS 9.8)
- Upgraded to musl libc 1.2.5 for static builds
- Improved include path validation — paths > 260 chars now handled correctly

## v3.9.1 (2026-02-08)
- Performance improvements in object file linking
- Fixed false-positive warnings on GCC 13

## v3.9.0 (2025-12-01)
- Added aarch64 support
- Reduced binary size by 18%

## v3.8.2 (2025-09-14)
- Initial public release
