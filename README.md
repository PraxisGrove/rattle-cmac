# rattle-cmac

RFC 4493 / NIST SP 800-38B `AES-128-CMAC` & `AES-256-CMAC` with `K1`/`K2` subkeys (all 4 RFC 4493 vectors) — part of the `PraxisGrove` Pure-Rattle extended standard library (`rattle-stdx`).

## Targets

- `//rattle_cmac`: Pure-Rattle library targeting `x86_64-linux`.
- `//rattle_cmac_test`: Unit test suite.
- `formal/src/Lib.antt`: Mechanized AnTT formal verification suite (checked by both `antt` fast kernel and `antt-core` Aeneas-proved kernel).

## License

Apache-2.0
