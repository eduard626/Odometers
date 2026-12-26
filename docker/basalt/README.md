# Basalt image

This image contains Basalt 0.1.7. Docker builds it from the source in `third_party/basalt`.

Run all commands from the repo root.

## Get the source

```
git submodule update --init --recursive third_party/basalt
```

Use a normal clone. Do not use a shallow clone or a git worktree.
Do not omit `--recursive`. The build reads the full vcpkg git history from `.git/modules`.

## Build

```
docker build -f docker/basalt/Dockerfile -t odometers/basalt:0.1.7 .
```

The first build is long, because vcpkg compiles the dependencies.
If the build uses too much memory, add `--build-arg JOBS=4`.

The binaries use the `x86-64-v3` instruction set. The CPU must have AVX2.

## Versions that can change

- Clang: the major version is 21, from apt.llvm.org. The first build used 21.1.8.
- apt packages: the build installs the versions that the apt repositories supply on that day.

## Smoke test

```
docker run --rm odometers/basalt:0.1.7 basalt_vio --help
```

The command must print the usage text.

## EuRoC files in the image

- Calibration: `/usr/local/etc/basalt/euroc_ds_calib.json`
- Configuration: `/usr/local/etc/basalt/euroc_config.json`
