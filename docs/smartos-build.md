# SmartOS build notes

These notes capture the SmartOS portability fixes used for the local bhyve
TPM 2.0 test runtime.

Base upstream commit:

```text
521c510 tpmlib: Introduce TPMPROP_TPM2_BUFFER_MAX and set it to 4096 for now
```

The source changes are intentionally small:

- Use `strchr(3C)` instead of the legacy `index(3C)` helper in
  `RuntimeProfile.c`.
- Include `<string.h>` where the string helpers are used.
- Treat `__sun` like the other endian-aware platforms in
  `TpmProfile_Common.h`.

The local SmartOS install prefix used by the test host was:

```sh
./bootstrap.sh
./configure \
  --prefix=/build/opt/swtpm \
  --with-openssl \
  --disable-dependency-tracking \
  --disable-static-tests \
  --disable-hardening
gmake
gmake install
```

The resulting runtime was bundled with `swtpm` and copied to the test host as
`/zones/build/opt-swtpm`.
