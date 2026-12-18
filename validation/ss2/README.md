# SPARCstation 2 verification

The files here are review materials for NME. The two PNGs show the same command on separate copies of a SunOS 4.1.3 disk with the SUN4-75 CG3 wiring. The only emulator module changed between those runs was the generic bus. The guest started from the PROM with `boot disk` in both runs. The host was an Apple silicon Mac with local ARM build adaptations and an SDL display capture hook. No guest disks or ROMs are included.

## Checks without a guest image

Use the C files and `checks.mk` from this directory with the NME revision you want to test. Run these commands from the top of a configured, built and installed NME build directory. Set `checks` to the absolute path of this directory. The checks use GNU Make and expect the static plugin archives that libtool normally builds alongside the shared modules.

```sh
make -f Makefile -f "$checks/checks.mk" check-ss2-bus
make -f Makefile -f "$checks/checks.mk" check-ss2-bridge
```

- The bus check drives the actual generic bus using synthetic connections. On 6074f58, the first check receives priority 5 when it expects 7. With the routing fix, it checks assertion, deassertion, sharing, acknowledgments, a second device on 5, RESET, a slot without an IPL, a non-slot connection and a reserved IPL. Both fiber and native thread modes should pass.
- The bridge check initializes a CG3, then passes its interrupt to the STP2220 mapping function for the four SBus card slots. The expected interrupt diagnostic indices are 5, 13, 21 and 29. This check does not boot an Ultra 1.
