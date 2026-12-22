# Lisa la Grande and Fredericka the Great · Сравнение

[Interactive specimen](https://gsemenenkov.github.io/lisa-la-grande/?lang=en#compare) · [Сравнить свой текст](https://gsemenenkov.github.io/lisa-la-grande/ru.html#compare)

![Comparison of COFFEE, HILL and 3, set in each font at 68 pt](docs/comparison.png)

## What to look for

The original *Fredericka the Great* by Crystal Kluge has fine, open pencil strokes. Lisa preserves that texture while adding weight to the strokes, separating close serifs and extending the alphabet. The outlines and advance widths of all 52 letters A–Z and a–z differ between the two fonts. The original often fits a narrower space. Lisa is useful when a title needs consistent letterforms across scripts, or when figures must align.

**COFFEE** shows the clearance between the two F serifs. Turn off contextual alternates to see the same hatch pattern twice on the E. In **Typography**, look at the left stroke of the two lowercase y’s, just below the serif. Try **Зал № 3** to see how Lisa distinguishes Cyrillic З from the numeral 3. The original lacks Cyrillic, so the tester suppresses that line instead of substituting a system font.

## На что обратить внимание

У оригинала Кристал Клюге тонкая, воздушная штриховка. Lisa сохраняет карандашный характер и усиливает штрихи. У всех 52 букв A–Z и a–z изменены контуры и ширина набора. В слове **COFFEE** сравните просвет между засечками двух F и разницу штриховки в паре EE. В слове **Typography** посмотрите на левый штрих обеих строчных y сразу под засечкой.

У Lisa появились буквы шести кириллических алфавитов, привязки для диакритики, табличные цифры и варианты повторов. В **Зал № 3** цифра отличается от буквы плоской вершиной. Оригинал во многих словах компактнее. При замене гарнитуры проверьте переносы и межстрочный интервал.

## Repertoire · Состав

| Metric / Параметр | Fredericka 1.001 | Lisa 1.1.0 |
| --- | ---: | ---: |
| Glyph records in TTF / Записи глифов TTF | 229 | 2 306 |
| Mapped Unicode code points / Символы Unicode | 226 | 503 |
| Latin Extended-A | 10 / 128 | 128 / 128 |
| Cyrillic / Кириллица U+0400–04FF | 0 | 98 |
| Combining marks / Знаки U+0300–036F | 0 | 15 |
| Legacy kerning pairs / Пары kern в TTF | 0 | 57 398 |
| GSUB + GPOS | — | ✓ |
| TTF size / Размер TTF | 484 664 B | 2 289 624 B |

**Living Pencil.** 373 letters and digits have three distinct drawings each. The desktop font uses 986 extra internal components to share contours. The TTF has 2,306 glyph records, the full WOFF2 has 1,320 and [WOFF2 Compact](docs/fonts/LisalaGrande-Regular-Compact.woff2) has 529. All three map the same 503 Unicode characters. Compact omits `calt` and the extra drawings. To preview it in the tester, turn off contextual alternates.

**Живая штриховка.** У 373 букв и цифр по три рисунка. В настольном файле 986 внутренних компонентов позволяют повторно использовать общие контуры. В TTF хранится 2 306 записей глифов, в полном WOFF2 — 1 320, в WOFF2 Compact — 529. Все три файла поддерживают одни и те же 503 символа Unicode. В Compact исключены `calt` и дополнительные рисунки для этой функции. Чтобы увидеть результат в сравнении, выключите чередование штриховки.

Lisa retains all 226 original code points and adds 277. The larger file includes extra outlines and layout tables. Only the desktop TTF carries legacy kerning. The WOFF2 uses GPOS.

Сохранены все 226 исходных кодовых позиций и добавлены 277. Размер вырос за счёт новых контуров и таблиц. Классический кернинг включён только в TTF. Веб-версия использует GPOS.

## Advance widths · Ширина набора

| Text | Fredericka, px | Lisa, px |
| --- | ---: | ---: |
| Lisa la Grande | 682.69 | 694.78 |
| Typography | 503.63 | 538.31 |
| COFFEE | 407.16 | 434.34 |
| HILL | 268.69 | 298.31 |
| AVATAR | 362.63 | 390.09 |
| office | 246.75 | 238.50 |
| Toffee | 284.72 | 281.44 |

**Kerning.** In Lisa, enabling kerning changes AVATAR from 450.09 to 390.09 px. Of 2,704 ordered pairs from A–Z and a–z, 1,982 change advance in Lisa when kerning is toggled, compared with 0 in this Fredericka file. This measures the reach of kerning. An unchanged pair can already be spaced correctly.

**Кернинг.** При включении кернинга AVATAR в Lisa становится на 60 px короче. Из 2 704 сочетаний базовой латиницы у 1 982 меняется ширина. В проверенной Fredericka таких пар нет. Это характеристика работы функции. Многим парам дополнительная коррекция не требуется.

## Measurement notes · Методика

Files are the project’s original Fredericka Regular 1.001 and Lisa la Grande Regular 1.100. Results apply to these files. Unicode counts come from the best cmap, glyph counts from maxp. Both use 1,024 units per em. HarfBuzz shapes each word with default settings. Advance = sum of x advances × 96 / 1,024. No tracking or synthetic bold. Pair testing disables standard ligatures in both runs and changes only kern. Displayed widths are rounded to two decimals, half up. Screen rendering may round differently.

Проверены именно указанные файлы. Число символов взято из cmap, число глифов из maxp. Ширина — сумма шагов глифов после набора в HarfBuzz при 96 px, без трекинга и искусственного утолщения. В тесте пар функция liga отключена в обоих режимах, меняется только kern. Ширина набора не равна ширине видимого контура.

```text
SHA-256
5a98e88eaa06288c4c55df2e85d611fff36c23dee770c9babcba12bef922676a  FrederickatheGreat-Regular.ttf
4f0a6d1dfc34a00b4a5042fb9aaa391a2fa747bd4557d829f881edbe4ce665db  LisalaGrande-Regular.ttf
```

[Original design and license](OFL.txt) · [Font history](FONTLOG.txt) · [English](README.md) · [Русский](README.ru.md)
