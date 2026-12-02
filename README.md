# Magna Power Innovations license registry

This public repository holds only activation-file SHA-256 hashes and their status. Do not upload `.lic` files, license secrets, customer details, GitHub credentials, private keys or passwords.

## EZOC G1

Registry: [`ezoc-g1/licenses.txt`](ezoc-g1/licenses.txt).

The first line is `EZOC-G1-REGISTRY-V1`. Each following record contains exactly a lowercase SHA-256 hash, one space, and either `active` or `revoked`. Each hash must occur once.

EZOC G1 hashes the exact bytes of an imported license file and reads this registry over HTTPS on every launch. Active licenses may open the menu. Revoked, unknown, malformed or altered licenses are denied on an online check. A successful online approval can be cached for up to seven days for network outages; an explicit denial removes that local approval. Offline use cannot observe a later revocation until connectivity returns or the seven-day approval expires. Registry changes may also be subject to GitHub/CDN propagation delay.

## Issue a license

Create a separate activation document with a unique, cryptographically random secret and product identifier. Deliver that file privately to its holder. Add only its SHA-256 here with status `active`. Do not bundle a valid license into the public installer.

## Revoke a license

Change that record's status from `active` to `revoked` and commit it. Keep the hash to record the revocation. Do not change another holder's record. Do not enter the license secret here.

This registry controls the EZOC G1 launcher. It does not encrypt extracted HTML or media and is separate from Windows Authenticode publisher signing. A license is transferable unless a separate device-binding policy is implemented.
