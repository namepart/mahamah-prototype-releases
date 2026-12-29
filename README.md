# Prototype releases

Finished packages of a static design prototype with fictional data. This repository holds no source code.

Each release holds the package, `manifest.json` with the hash of every file, and `manifest.json.sig`, an Ed25519
signature of the manifest. The prototype installs a release only when the signature fits.
