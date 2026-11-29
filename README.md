# Katl extension template

A template for an external system extension for KatlOS, built against the
external extension ABI `katl-extension-1` (ADR-020 in
[katl-dev/katl](https://github.com/katl-dev/katl)). The example extension is
[dufs](extensions/dufs).

The repository's recipes, workflows and scripts are MIT licensed (see
[LICENSE](LICENSE)), and each built extension also carries the licenses of the
upstream software it packages.

## Layout

```text
extensions/<name>/
  recipe.yaml                   what goes into the bundle, and its versions: list
  rootfs/                       files copied into the bundle: usr/ to the sysext, etc/ to the confext
```

## Versions

An extension's `recipe.yaml` ends with a `versions:` list. Each entry is one
supported line of the extension, with its `version`, `revision` and `sources`.
A source is a `url` and a `sha256`, and `${version}` and `${arch}` are the only
substitutions in a URL. The `# renovate:` annotation on the line above an
entry lets Renovate update that entry. Starting a new line, or keeping an old
one, is a manual edit: Renovate never adds a line.

`katlctl system-extension pin dufs 0.47.0` writes the digests of an entry's
sources into the recipe, and `katlctl system-extension build dufs` builds the
bundle.
