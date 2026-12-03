# DaggerConnect

<!-- backpack-daggerconnect-release-repository -->

Binary releases of the supplied DaggerConnect packages used by BackPack.

## Current release

[v5.0.0](../../releases/tag/v5.0.0) is the default package for new Linux amd64 installations.
BackPack resolves the latest stable release from this repository when this core is first installed.

The supplied executable is preserved byte-for-byte.
SHA-256: 8da689f9fe74759e21db6f8e5e9ef5cf34437ee3dfacaa9e64656f2fff47e4d8.

The package displays v5.0.0-stable. Its embedded executable reports v4.3.1-stable.
The package release number follows the repository owner's requested label.
This repository distributes the supplied binaries and installer. It does not contain their source code.

The release includes the supplied runtime.tar.gz, runtime-manifest.json and install.sh.
BackPack verifies the Ed25519-signed SHA256SUMS before installation and verifies the private runtime.
Python 3, libpcap, iproute2 and iptables are installed by the BackPack updater when needed.
The private compatibility runtime is used on systems with glibc older than 2.34.
The provided executable and installer are unmodified.

## Select a release

Use BackPack Health check to download the latest release or choose an earlier version.
The previous v4.3.1-free release remains available for rollback.

On both endpoints, select the same package:

sudo backpack daggerconnect update v5.0.0

To return to the preceding package:

sudo backpack daggerconnect update v4.3.1-free

Running tunnels use a newly selected release the next time they start.
