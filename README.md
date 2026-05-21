# Plana Codex Pets

Custom Codex pet assets for Plana.

This repository contains two installable variants:

- `plana`: the original version.
- `plana-smooth`: a smoother version with cleaner small-size rendering.

## Preview

### Plana

![Plana contact sheet](./pets/plana/contact-sheet.png)

### Plana Smooth

![Plana Smooth contact sheet](./pets/plana-smooth/contact-sheet.png)

## Files

Each pet folder contains:

- `pet.json`: Codex pet manifest.
- `spritesheet.webp`: final spritesheet used by Codex.
- `contact-sheet.png`: preview sheet for all animation rows.

## Install

Install both pets into your local Codex pets directory:

```bash
mkdir -p ~/.codex/pets/plana ~/.codex/pets/plana-smooth
cp pets/plana/pet.json ~/.codex/pets/plana/pet.json
cp pets/plana/spritesheet.webp ~/.codex/pets/plana/spritesheet.webp
cp pets/plana-smooth/pet.json ~/.codex/pets/plana-smooth/pet.json
cp pets/plana-smooth/spritesheet.webp ~/.codex/pets/plana-smooth/spritesheet.webp
```

## Notes

- Built from a custom `hatch-pet` workflow in Codex.
- The published files are final packaged assets plus contact-sheet previews.
- Intermediate generation files are not included in this repository.
