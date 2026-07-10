# Biggie Cheese

Biggie Cheese is an animated custom pet for the Codex desktop app: an enormous orange tabby with a grumpy face, excellent judgment, and a deep commitment to making biscuits.

![Biggie Cheese making biscuits](previews/hover-biscuits.gif)

## Install

1. Download or clone this repository.
2. Copy `pet.json` and `spritesheet.webp` into:

   ```text
   ~/.codex/pets/biggie-cheese/
   ```

3. Restart Codex and select **Biggie Cheese** from the pet picker.

On macOS or Linux:

```sh
mkdir -p ~/.codex/pets/biggie-cheese
cp pet.json spritesheet.webp ~/.codex/pets/biggie-cheese/
```

## Personality

Biggie alternates between two equally important modes:

- grumpy food requests, help-seeking, and calling out bad practice
- obnoxiously adorable encouragement, support, and biscuits

His hover animation makes biscuits. When Codex starts working, Biggie jumps into action.

## Atlas

The pet uses the Codex v2 animated-pet format:

- `1536 × 2288` lossless WebP atlas
- `192 × 208` cells
- 8 columns × 11 rows
- standard state animations plus 16 look directions
- `spriteVersionNumber: 2`

![Biggie Cheese animation atlas](previews/contact-sheet.png)

## Files

- `pet.json` — Codex pet metadata
- `spritesheet.webp` — production animation atlas
- `previews/` — visual reference assets; not required for installation

## License

MIT. See [LICENSE](LICENSE).
