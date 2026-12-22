# Ankimon Sprites

Pokemon sprites, sounds, and badge assets for the [Ankimon](https://github.com/h0tp-ftw/ankimon) Anki addon.

## Contents

| Folder | Files | Description |
|--------|-------|-------------|
| `front_default/` | ~3,600 | Front-facing Pokemon PNGs (including shiny + gender variants) |
| `front_default_gif/` | ~3,300 | Front-facing animated GIFs (including shiny + gender variants) |
| `back_default/` | ~3,100 | Back-facing Pokemon PNGs (including shiny + gender variants) |
| `back_default_gif/` | ~3,300 | Back-facing animated GIFs (including shiny + gender variants) |
| `items/` | ~360 | Item sprites (pokeballs, potions, TMs, etc.) |
| `badges/` | ~68 | Achievement badge artwork |
| `sounds/` | ~1,000 | Pokemon cry sound effects (.ogg) |
| `missing_back/` | ~38 | Placeholder sprites for missing back views |

### File names

Each Pokemon sprite is named after its PokeAPI ID: `1` to `1025` for species, and `10001` and up for forms such as Megas, Gigantamax, regional forms and Totems. For example, `10034` is Mega Charizard X.

Every Pokemon and form should have these eight files:

| View | PNG | GIF |
|------|-----|-----|
| Front | `front_default/<id>.png` | `front_default_gif/<id>.gif` |
| Shiny front | `front_default/shiny/<id>.png` | `front_default_gif/shiny/<id>.gif` |
| Back | `back_default/<id>.png` | `back_default_gif/<id>.gif` |
| Shiny back | `back_default/shiny/<id>.png` | `back_default_gif/shiny/<id>.gif` |

Pokemon whose females look different can also have a `female/` version, such as `front_default/female/<id>.png` and `front_default/shiny/female/<id>.png`.

If a file is missing, Ankimon tries another view of the same Pokemon. If it finds none, it shows a placeholder image.

## Download

**For Ankimon users:** Sprites are downloaded automatically on first launch. When this repo changes, Ankimon offers the new sprites the next time you open your profile. You can also check under **Ankimon → Help → Check for Updates → Sprites**.

**Direct download:**
- [GitHub Releases](https://github.com/h0tp-ftw/ankimon-sprites/releases/latest) (sprites.zip)
- [HuggingFace Mirror](https://huggingface.co/datasets/h0tp/ankimon-sprites) (sprites.zip via LFS)

## How it works

This repo is the single source of truth for all Ankimon sprite assets.

On every push to `main`, a GitHub Action:
1. Builds `sprites.zip` from the repo contents
2. Publishes it as a GitHub Release with SHA256 checksum
3. Pushes the ZIP to the HuggingFace mirror

Ankimon's download dialog fetches from these mirrors when a user first installs the addon. After that, it downloads only the files that changed, straight from this repo.

## Contributing

To add or update sprites:
1. Fork this repo
2. Add/replace files in the appropriate folder, using the [file names](#file-names) above
3. Look at every new sprite and check that:
   - front sprites show the front and back sprites show the back (some are stored the wrong way round upstream)
   - shiny sprites use the shiny colors
   - GIFs are animated
4. Open a PR that says where the sprites came from

The ZIP and HuggingFace mirror update automatically on merge.

## License

All Pokemon-related imagery, names, and trademarks are the property of Nintendo, The Pokemon Company, and Game Freak. See [LICENSE](LICENSE) for full disclaimer.

Sprite assets sourced from [PokeAPI](https://github.com/PokeAPI/sprites) under [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). Most files are exact copies: PNGs from its default set, and GIFs from its Showdown set or, where that has none, its Gen V community animations.
