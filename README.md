# DaggerConnect Free

<!-- backpack-daggerconnect-release-repository -->

Binary releases of the supplied DaggerConnect core used by BackPack.

The active release is [v4.3.1-free](../../releases/tag/v4.3.1-free) for Linux amd64.
The supplied executable is preserved byte-for-byte with SHA-256
63100d0c2e168f447c1478b08544dfb145c0c2a6bc84318ed2862c7e4131b25e.

The release includes the original private glibc runtime and runtime manifest.
BackPack verifies the Ed25519-signed SHA256SUMS and all extracted libraries.
The compatibility loader is used on systems with glibc older than 2.34.
libpcap, iproute2 and iptables are required and installed by the updater.

Both tunnel endpoints must run this same build. The supplied install.sh,
TESTS.json and LIBC-COPYRIGHT.txt accompany the executable.

Install or select the release through BackPack Health Check or run
sudo backpack daggerconnect update v4.3.1-free on each endpoint.
