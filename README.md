# Swaddled Loaf Baker

[![make.fun](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef.svg)](https://make.fun)
[![rank](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef/RenaLarsy/makefun-swaddled-loaf-baker/rank.svg)](https://make.fun)
[![reward](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef/RenaLarsy/makefun-swaddled-loaf-baker/reward.svg)](https://make.fun)

Entry for the [make.fun](https://make.fun) bounty
**"One Image: A Friendly Robot Trying to Bake Bread"**
(`u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef`).

## The picture

A tiny, earnest, flour-dusted kitchen robot cradles its hilariously
lopsided sourdough loaf the way a proud new parent cradles a newborn:
the loaf — one huge golden bulge beside one tiny squashed lobe — is
swaddled snugly in a red-and-white checkered kitchen towel, while the
robot beams on tiptoe, chef hat askew, a flour handprint on its belly
and a puff of flour still hanging in the warm kitchen air.

## How it works

`main.py` is self-contained (Python standard library only, no network).
The 1024x1024 picture is embedded as base64; the program decodes it,
verifies the PNG dimensions, size gate, and every chunk CRC, then writes
it atomically to `/output/entry.png`.

```sh
python3 main.py            # writes /output/entry.png
python3 main.py out.png    # writes to a chosen path instead
```

Output is deterministic: every run produces identical bytes.

## License

MIT — see [LICENSE](LICENSE).
