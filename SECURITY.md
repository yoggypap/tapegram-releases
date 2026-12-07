# Security

## Update signature

Tapegram verifies every update package before installing it with this public key (minisign, key ID `81964E8BBD9E7B57`):

```
untrusted comment: minisign public key: 81964E8BBD9E7B57
RWRXe569i06WgdO0bbVBsu64lsrIjiAPcyO7o3YFweYd6D9saDn9AE4T
```

Each `.sig` file next to a package is the base64 of a minisign signature whose trusted comment names the file and the
version it was signed for. To check a package by hand:

```sh
base64 -D -i Tapegram_<version>_aarch64.app.tar.gz.sig > package.minisig
minisign -Vm Tapegram_<version>_aarch64.app.tar.gz -x package.minisig -P RWRXe569i06WgdO0bbVBsu64lsrIjiAPcyO7o3YFweYd6D9saDn9AE4T
```

Every release also carries `SHA256SUMS`.

## Reporting a problem

Please do not open public issues for security problems; contact the maintainer privately through GitHub.
