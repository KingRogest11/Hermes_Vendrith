# QA Technical Reference

Load this reference when validating PNG assets, pixel-art constraints, image libraries, checksums, tiled edges, or regression cases. The core skill remains authoritative for reporting and independence rules.

## PNG and pixel-art validation

- Check file presence and actual file format, not only the extension.
- Check dimensions, color mode, alpha across every pixel when required, palette limits, and checksums where applicable.
- Do not sample only one pixel when the requirement applies to the whole image.
- For PNG, Pillow exposes the detected format as `image.format` (normally `"PNG"`). If checking the raw signature, the full eight-byte PNG signature is `89 50 4E 47 0D 0A 1A 0A`; never use JPEG signature bytes as a PNG check.
- RGBA means four 8-bit channels (32 bits per pixel).
- A check of alpha at (0, 0) proves only that pixel's alpha, not that all pixels are opaque. A regression pixel at (63, 63) is a useful counterexample when testing a 64×64 image.
- For Pillow, `Image.size` is a (width, height) tuple; do not use nonexistent `.width` or `.height` members on that tuple.
- Pillow `Image.getcolors(maxcolors)` returns a list of (count, color) pairs or `None` when the number of colors exceeds the supplied limit. It is not a tuple containing a count and list.

## Threshold and regression semantics

- Respect threshold semantics exactly. “At most 8” means 8 is PASS and 9 is FAIL; “exactly 8” is a different requirement.
- For each regression case, state the expected result from the acceptance criterion first, then the actual result implied by the code.
- Include relevant adversarial boundary cases. For PNG validation these may include:
  - wrong file format with a .png suffix;
  - wrong dimensions;
  - wrong mode;
  - a non-opaque pixel away from (0, 0);
  - exactly the allowed number of colors;
  - one color above the limit.
- Verify return types and API semantics, not just method names. Check snippets for valid syntax and correct API usage before recommending them.

## Tiling and visual inspection

- For tileable assets, inspect the specified edges and generate nearest-neighbor tiled previews when requested.
- State which edges and tile arrangement were inspected.
- Distinguish automated checks from visual inspection. A generated preview is not proof that a numerical or file-format check passed.
- Do not infer failure from a filename, visual appearance alone, or an unrelated property.

## Test execution

- Run tests when the environment permits.
- If a test cannot run because a dependency, input, permission, or tool is unavailable, mark it NOT TESTED or BLOCKED and state the exact reason.
- Preserve failing outputs and report exact paths.
