---
title: Check commit signatures with git cat-file
date: 2026-12-08
---

# Check commit signatures with git cat-file

Git lets us sign commits using ssh. Verifying commits can be done with:

```shell
git verify-commit <commit>
```

But this only works when `gpg.ssh.allowedSignersFile` is configured.

To check (but not verify!) if the commit was signed using ssh use:

```shell
git cat-file commit <commit>
```

The following block means that the commit was signed.

```plaintext
gpgsig -----BEGIN SSH SIGNATURE-----
 U1NIU0lHAAAAAQAAAZcAAAAH...
 -----END SSH SIGNATURE-----
```
