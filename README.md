# aporetic-custom

Custom build of [protesilaos/aporetic](https://github.com/protesilaos/aporetic) compiled against upstream [be5invis/Iosevka](https://github.com/be5invis/Iosevka) at commit `8c63218` (post `v33.2.2`).

## Changes from upstream Aporetic

- Width changed from `shape = 525` to `shape = 600` across all four variants (`aporetic-sans-mono`, `aporetic-sans`, `aporetic-serif-mono`, `aporetic-serif`).
- Added `medium` (`500`) and `semibold` (`600`) weights alongside `regular` (`400`) and `bold` (`700`) in upright and italic.
- Enabled `default-calt` ligatures on all four variants.
- Set `exportGlyphNames = true` for ligature support in Kitty.
- Built with `ttfautohint` hinting (`TTF/`).

## Prebuilt fonts

Download the hinted `.ttf` archive from the [Releases](https://github.com/theKAOSSphere/aporetic-custom/releases) page.

## Rebuilding from source

Requires Node.js, `npm`, and `ttfautohint`.

```sh
git clone --filter=blob:none https://github.com/be5invis/Iosevka.git
cd Iosevka
git checkout 8c63218
cp /path/to/aporetic-custom/private-build-plans.toml .
npm install
npm run build -- ttf::aporetic-sans-mono ttf::aporetic-sans ttf::aporetic-serif-mono ttf::aporetic-serif
```

The hinted `.ttf` files are output under `dist/aporetic-*/TTF/`.

## License

See [LICENSE.md](LICENSE.md).
