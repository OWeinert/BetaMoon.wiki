# Override script assets with texture packs

[Assets](API-Assets) / Texture-pack overrides

**Target: BetaMoon 0.6.1 development (`dev`).**

Place BetaMoon override files beneath `betamoon/` at the root of the texture-pack ZIP. The selected pack supplies overrides; files it does not replace use the script's defaults. Selecting Default restores those defaults.

## Registered assets

Registered keys determine the override location:

```text
betamoon/<namespace>/<category>/<key-path>.<extension>
```

Categories currently supported here are `textures` and `sounds`. Preserve the sound file's format (`ogg` or `wav`). Use `asset:getOverridePath()` to obtain the exact expected path.

| Registered asset | Override entry |
| --- | --- |
| Texture `mymod:blocks/slate` | `betamoon/mymod/textures/blocks/slate.png` |
| Sound `mymod:machine/click` with OGG default | `betamoon/mymod/sounds/machine/click.ogg` |
| Sound `mymod:machine/alarm` with WAV default | `betamoon/mymod/sounds/machine/alarm.wav` |

The script's default file location does not determine a registered asset's override path. Authors can relocate default files while preserving the key and format.

## Direct file paths

For an unregistered texture or sound path, prefix that exact relative path with `betamoon/`:

| Script path | Override entry |
| --- | --- |
| `dummy.png` | `betamoon/dummy.png` |
| `textures/slate.png` | `betamoon/textures/slate.png` |
| `mymod/Textures/Guard.PNG` | `betamoon/mymod/Textures/Guard.PNG` |
| `mymod/sounds/click.ogg` | `betamoon/mymod/sounds/click.ogg` |

Direct paths preserve case and directory structure, with backslashes normalized to slashes. ZIP entries are case-sensitive. Use lowercase names for portability. Paths must stay relative and cannot contain `..`, absolute locations, or empty directory segments.

## Example pack layout

```text
MyPack.zip
  pack.png
  pack.txt
  betamoon/
    dummy.png
    mymod/
      textures/blocks/slate.png
      sounds/machine/click.ogg
```

Overrides follow the same supported file types and size limits as [asset registration](API-Assets). Keep texture layout and proportions appropriate for the block, item, armor, or GUI using the image. Block/item textures are scaled to 16×16.

## Refresh and troubleshoot

After changing files in the selected ZIP, call `betamoon.assets:refresh()` from a script callback. The request runs on the next client tick. Re-selecting a pack also refreshes content.

If an override cannot be read or decoded, BetaMoon reports the asset and pack entry and tries the script default. If both replacement sources are unusable, an already loaded asset retains its previous content. Check warnings in the Scripts screen or launcher console, and inspect `asset:getSource()` to see the source actually in use.

Install BetaMoon's [Java agent as described in the installation guide](Install-Instructions) for standalone texture loading and native texture refresh integration. Packs supply image and sound files; they do not replace scripts or gameplay definitions.
