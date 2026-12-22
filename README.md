[![Lisa la Grande in Latin and Cyrillic, with samples from Лёд, Київ, Łódź and Život](docs/cover.png)](https://gsemenenkov.github.io/lisa-la-grande/)

# Lisa la Grande

**[Download 1.1.0](https://github.com/GSemenenkov/lisa-la-grande/releases/download/v1.1.0/LisalaGrande-1.1.0.zip)** · [Try your text](https://gsemenenkov.github.io/lisa-la-grande/?lang=en) · [PDF specimen](https://github.com/GSemenenkov/lisa-la-grande/releases/download/v1.1.0/LisalaGrande-Specimen-1.1.0.pdf) · [Previous releases](https://github.com/GSemenenkov/lisa-la-grande/releases) · [По-русски](README.ru.md)

Lisa la Grande is a pencil-textured display serif for book covers, posters and signs. It pairs a reworked Latin alphabet with the full Latin Extended-A block and six Cyrillic alphabets. One Regular style covers 503 Unicode characters.

## Living Pencil · 1.1.0

**One letter. Three pencil textures.** Living Pencil gives each of 373 Latin and Cyrillic letters and digits three patterns of hatching. Look at the three A’s in *BANANA*, or the two Z’s in *JAZZ*. With contextual alternates enabled, a repeat can pick up a new pattern without changing the spacing. Enter *2222* to see the first texture return on the fourth digit.

[Try the hatching controls](https://gsemenenkov.github.io/lisa-la-grande/?lang=en#hatching) · [Explore eight designs](https://gsemenenkov.github.io/lisa-la-grande/?lang=en#gallery)

The font looks back up to eight positions within a run of letters or digits. Each pattern follows the text, so typing the same word again gives the same result. The previous release offered two drawings for 36 characters. Apps that disable contextual alternates show the base drawings.

## Start here

Download **LisalaGrande-1.1.0.zip** from [Releases](https://github.com/GSemenenkov/lisa-la-grande/releases/tag/v1.1.0) and extract it. Open `specimen.html` offline. Choose from 22 interface languages, replay the lettering, try a pangram, set a full alphabet or browse all 503 Unicode characters. Install the TTF for desktop use. For websites, choose one of the two WOFF2 files below. Start at 48 px or larger to see the pencil marks.

## Compared with Fredericka the Great

![Fredericka and Lisa at 68 pt, showing the serifs in COFFEE and HILL and the shape of 3](docs/comparison.png)

- **Cyrillic.** Russian, Ukrainian, Belarusian, Bulgarian, Serbian and Macedonian alphabets. Bulgarian uses the default Cyrillic forms. The flat top of the numeral 3 distinguishes it from Cyrillic З.
- **European Latin.** All 52 letters A–Z and a–z have revised outlines and advance widths. Lisa covers all 128 characters in Latin Extended-A and includes combining accents and positioning for stacked marks.
- **Spacing.** New sidebearings and kerning separate closely set serifs. The original is lighter and often more compact. Check line breaks when switching.
- **Pencil texture.** Repeat a letter in *COFFEE*, *КАРАМЕЛЬКА* or *L’ÉTÉ* to see the texture change.
- **Figures and signs.** Tabular figures, three automatic fractions, case-sensitive punctuation, four arrows and additional currencies.

[Compare both fonts at the same size](https://gsemenenkov.github.io/lisa-la-grande/?lang=en#compare) · [See measurements and trade-offs](COMPARISON.md)

If you already have [1.0.0](https://github.com/GSemenenkov/lisa-la-grande/releases/tag/v1.0.0) installed, replace the previous Regular font and reopen your applications. On the web, update the font URL or clear the old cached copy.

## Web use

| Web font | Size | Repeated letters and digits |
| --- | ---: | --- |
| [WOFF2](docs/fonts/LisalaGrande-Regular.woff2) | 778 KB | Up to three pencil textures with `calt` enabled |
| [WOFF2 Compact](docs/fonts/LisalaGrande-Regular-Compact.woff2) | 413 KB | One consistent texture per character |

**Compact** is 46.9% smaller. Both files cover all 503 Unicode characters and share the same base outlines, spacing, kerning, ligatures and accents. Compact omits contextual alternates and their extra drawings. To preview it, switch off the alternates in [Living Pencil](https://gsemenenkov.github.io/lisa-la-grande/?lang=en#hatching).

Copy one WOFF2 file and [OFL.txt](OFL.txt) alongside your stylesheet. For Compact, replace the filename in the CSS below with `LisalaGrande-Regular-Compact.woff2`. You only need one file.

```css
@font-face {
  font-family: "Lisa la Grande";
  src: url("./LisalaGrande-Regular.woff2") format("woff2");
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}

.headline {
  font-family: "Lisa la Grande", Georgia, serif;
  font-size: clamp(3rem, 7vw, 7rem);
  line-height: 1.35;
  font-weight: 400;
  font-kerning: normal;
  font-synthesis: none;
}
```

## OpenType features

| Tag | What to look for |
| --- | --- |
| `kern` | Compare AVATAR with kerning on and off. |
| `calt` | Compare the three A’s in BANANA (TTF and full WOFF2 only). |
| `liga` | Try office and flower. The fi and fl substitutions are disabled for Turkish, Azerbaijani and Crimean Tatar when the language is set. |
| `tnum` | Align 11:11 with 20:08 in a timetable. |
| `frac` | Convert standalone 1/4, 1/2 and 3/4. |
| `case` | Raise guillemets and dashes in uppercase titles. |
| `locl` | Set `lang="ro"` to display Ş and Ţ with a comma below (Ș and Ț). |
| `ccmp` | Look for dotless i and j before combining accents above. |
| `mark` | Check the placement of a combining acute accent over a letter. |
| `mkmk` | Try two stacked marks, as in ӑ́. |

Support depends on the application. Use the correct language tag, such as `lang="tr"`. Leave extra line spacing for stacked accents.

## Credits and license

**Lisa la Grande** by [Grigoriy Semenenkov](https://github.com/GSemenenkov) · [X @dev_73s](https://x.com/dev_73s). Latin redesign and expansion, Cyrillic design and OpenType development.

Based on *Fredericka the Great*, designed by **Crystal Kluge**, Tart Workshop. Copyright (c) 2011, Tart Workshop (a DBA of Font Diner, Inc). Fredericka the Great is a trademark of Font Diner, Inc DBA Tart Workshop and a Reserved Font Name. No endorsement by the original designer or rights holder is implied.

The specimen uses [Lora Medium and Lora Italic](https://github.com/cyrealtype/Lora-Cyrillic) by the Lora Project Authors for headings and tips. The Lora license is included in the specimen.

The fonts are distributed under the [SIL Open Font License 1.1](OFL.txt). Personal and commercial design work is welcome. Keep the copyright notice and license with redistributed fonts. The font files may not be sold on their own.

This repository distributes the finished fonts, documentation and specimen. [Font history](FONTLOG.txt) · [Report a rendering problem](https://github.com/GSemenenkov/lisa-la-grande/issues/new). Please include the exact text, language, app, operating system, size, features and a screenshot.
