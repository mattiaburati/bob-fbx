# FBX import checks

The [sample](../examples/pip.fbx) comes from [game_character.pipe](../examples/game_character.pipe) at 30 fps. Generate it with a local build of this branch.

```sh
bob eval --shape blink=1 --out pip.fbx examples/game_character.pipe
```

| Reader | What was checked on Windows |
| --- | --- |
| Maya 2027, FBX plug-in 2020.3.9 | Imported each of the six takes into a new scene. Each had 58 joints, ten skin clusters, changing world-space joint positions and a working blink weight. |
| Unreal Engine 5.9, Interchange | Imported a skeleton, one skeletal mesh, the blink morph target and six animation sequences with the expected durations. The commandlet reported zero warnings and zero errors. Material and texture import were disabled for this test. |
| Blender 5.2, native importer | Checked ten bound meshes, 58 bones, six actions, switching from walk to turn and back, and the blink key. Separate checks passed for instancing and combined shape keys. |

The clips run for 4.0 s (idle), 1.1 s (walk), 0.7 s (run), 1.3 s (jump), 1.0 s (turn) and 1.0 s (attack). These are import and motion checks. They do not measure vertex accuracy on every frame in every application.

In Blender 5.2 the legacy Python importer stopped on a light with a `CyclesLightSettings.cast_shadow` error. A separate native-importer material test read roughness as 0.7 but left metallic at 0 instead of 0.4. Check materials after importing.

## Tests and size

Compared with [Bob 95f4571](https://github.com/Bndrwe/bob/commit/95f457187c69bf40772d079a3ca7f1fc7989b084) on the same Windows machine. Both builds used Bob's Rust translation, host and Windows adaptations, rustc 1.100.1, the MSVC target, x86-64-v3, fat LTO, one codegen unit, panic abort and stripped symbols. These are local comparisons. The release toolchain and Linux Rattle build can give different sizes.

| rustc opt-level | Stock bytes | With FBX | Increase |
| --- | ---: | ---: | ---: |
| 3 | 1,095,168 | 1,196,544 | 101,376 |
| s | 981,504 | 1,036,800 | 55,296 |

The two FBX builds wrote byte-identical copies of Pip. The size experiment changes optimization for the whole program. It does not measure rendering speed. The project build flags are unchanged.

- The FBX, fur and output-format suites passed 16, 8 and 8 tests respectively. The MCP suite passed 102 checks.
- The upstream comparison matched on 249 of 249 entries (247 scripts with GLB and OBJ outputs or diagnostics, plus two renders).
- With the example textures prepared, the same corpus produced 205 FBX files. The other 42 inputs reported errors, including the missing-texture case.
- The three Metal integration patches applied without fuzz. The current branch has not been built on macOS or rechecked with the Linux Rattle prover here.
