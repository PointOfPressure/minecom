# Minecom

Vanilla Minecraft rebuilt from scratch on [Minestom](https://github.com/Minestom/Minestom), checked block for block against a real vanilla server.

## Status

Superseded by a ground-up Rust implementation; dormant and incomplete. Left up
because the verification approach and the numbers below are worth reading.

Most vanilla-on-Minestom projects stop at terrain that looks about right. This
aimed at real parity: the same world generation, structure layouts, mob
behaviour and redstone timing, driven by the actual Mojang data files (recipes,
loot tables, tags, biome parameters, NBT structure templates) extracted from the
official server jar. No Mojang server code, no copy-pasted client jar. Where a
mechanic was too expensive or out of scope, the source says so and it is tracked
rather than silently faked.

## Results

| Check | Result |
|---|---|
| Overworld region diff against vanilla 26.2, fixed seed, 1,296 chunks (36x36, 127.4M blocks) | 99.381792% bit-exact |
| Nether region diff | 99.419259% bit-exact |
| `--selftest` | 250+ deterministic data-engine checks |
| `--playtest` | 1,000+ headless gameplay checks |
| Tick latency under 15 bots, same hardware and seeds, against vanilla and Paper | matched or beat both; spawn-area p99 2.4x better than vanilla |

Full numbers: [`docs/BENCHMARKS.md`](./docs/BENCHMARKS.md). To check the parity
claim, `scripts/worldgen_region_diff.py` regenerates the comparison from scratch
against a real vanilla server; see its docstring.

<details><summary>How correctness was verified</summary>

- **Region diff.** A vanilla 26.2 dedicated server generates a region for a
  fixed seed, Minecom generates the same region, and every block is diffed.
  Measured deterministically (two identical runs with identical block counts)
  after a chunk-scheduling race in the measurement path itself was found and
  fixed. Every mismatch class in the remaining gap is identified and tracked.
- **`--selftest`** needs no live server and covers worldgen, structures, loot
  tables, recipes and biomes.
- **`--playtest`** boots the real server wiring, joins a fake player and drives
  combat, mob AI, structures, minecarts, boats, redstone, potions, enchanting,
  the Nether, the End and raids through the same event pipeline a real client
  uses.

Nothing landed unless both suites passed; anything touching worldgen needed a
fresh region diff. The worldgen number was a ratchet: a
change that lowered it did not land.

</details>

## Licence

AGPL-3.0, see [`LICENSE`](./LICENSE) before reuse. You may use, run, modify and
host it. If you run a modified version as a network service, you share your
modifications with your users. Contributions would have required a CLA.

No Mojang code is in this repository and never has been. Decompiled vanilla
source was used strictly as an offline behavioural reference and was
uncommittable. All bundled game data (`src/main/resources/vanilla/`) is
mechanically extracted from the official server jar by a re-runnable script.
Third-party dependencies and their licences are listed in [`NOTICE`](./NOTICE).
