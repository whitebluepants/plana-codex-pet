# Plana Codex Pet

Custom Codex pet based on Plana.

## Files

- `pet.json`: Codex pet manifest
- `spritesheet.webp`: final pet spritesheet used by Codex
- `contact-sheet.png`: preview sheet for all animation rows

## Preview

![Plana contact sheet](./contact-sheet.png)

## Install

Copy this folder into your local Codex pets directory:

```bash
mkdir -p ~/.codex/pets/plana
cp pet.json ~/.codex/pets/plana/pet.json
cp spritesheet.webp ~/.codex/pets/plana/spritesheet.webp
```

Or replace the existing `~/.codex/pets/plana/` files with the ones in this repository.

## Notes

- Built from a custom `hatch-pet` workflow in Codex.
- The published files are the final packaged assets only.
- Intermediate generation files are not included in this repository.
