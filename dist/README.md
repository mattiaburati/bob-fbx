# dist

`bob-linux-x86_64` is the static Linux x86-64 build of this fork, built with
`bazel build //:bob`. From this folder, run `sha256sum -c SHA256SUMS` to verify it
and `./bob-linux-x86_64 spec fbx` to see the [FBX options](../docs/FBX.md).
The original installers in `tools/` use upstream download URLs.
