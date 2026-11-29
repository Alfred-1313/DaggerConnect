# DaggerConnect Free

<!-- backpack-daggerconnect-release-repository -->

Private binary release repository for the DaggerConnect Free core used with BackPack.

| Version | Platform | Asset |
| --- | --- | --- |
| [v5.0.0-free](../../releases/tag/v5.0.0-free) | Linux amd64 (x86-64) | DaggerConnect-free-linux-amd64 |

The release contains the supplied, unmodified executable and its SHA-256
checksum. The SHA-256 digest matches the DaggerConnect Free core pinned in
[BackPack](https://github.com/Alfred-1313/BackPack/blob/main/internal/daggerconnect/launcher.go).
The supplied artifact contains only the Linux amd64 executable.

Each release includes SHA256SUMS and a detached Ed25519 signature in
SHA256SUMS.sig. Its signed message uses the BackPack release format with
the tag namespace daggerconnect/v5.0.0-free for this release. The signature
identifies the package published here by the repository owner.
