# kBuild for DragonBox

This repository tracks the kBuild tools used by [DragonBox](https://github.com/HenricHuntsman/DragonBox). The recorded Fedora 45 x86-64 build uses commit [796fb76d](https://github.com/HenricHuntsman/kBuild/commit/796fb76dfbe4f806d37d30ac0ac1a05ef9f425ff). The DragonBox submodule selects that revision independently of this README.

## Check an existing DragonBox checkout

Run these read-only checks from the DragonBox root.

```bash
git rev-parse HEAD:kBuild
git -C kBuild rev-parse HEAD
git -C kBuild status --short
kBuild/kBuild/bin/linux.amd64/kmk --version
```

The first two hashes should match. Check the status output for local changes before switching revisions.

## Fedora troubleshooting

For a failed link, inspect the failing command and the target's effective LDFLAGS. A read-only relocation involving g_SUPGlobalInfoPage occurred in DragonBox runtime test modules. The Alpha007 retry passes target-specific flags in DragonBox. No global linker policy or kBuild binary changes are required by that retry.

The Python dependency probe belongs to DragonBox under src/libs/xpcom18a4/python. A missing-package warning can occur even when Python.h exists. Check interpreter version, include directory and matching shared library together.

See [framework documentation](https://trac.netlabs.org/kbuild/wiki/Documentation), [build instructions](https://trac.netlabs.org/kbuild/wiki/Building), [history](ChangeLog) and [licence](COPYING).
