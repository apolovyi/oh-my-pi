# Maintained OMP

This fork supplies OMP for the paired OMP + Superpowers engineering profile. Upstream updates are reviewed and promoted deliberately; this branch is not an automatic upstream mirror.

## Initial baseline

- Upstream: [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi).
- Release: `v18.18.6`, commit `9058ab9d229663e229e2867824ba6df6f21e9e59`.
- Runtime: Bun `1.4.4`; local native build uses the committed `rust-toolchain.toml` and `Cargo.lock`.
- No functional upstream changes are carried in this initial OMP baseline.

Install JavaScript dependencies with `bun install --frozen-lockfile --ignore-scripts`. Build the host native addon explicitly with `bun run build:native`; CMake and Ninja are required on this Mac. Confirm that dependency locks and generated tracked files remain unchanged. Do not run `bun setup`: it also performs global linking.

The paired source identities, configuration, artifact checksums and compatibility outcome belong to the workstation deployment record in [tenzo-mac-config](https://github.com/apolovyi/tenzo-mac-config/tree/main/omp). A source baseline is not compatibility acceptance. Keep runtime credentials and session history outside this repository.
