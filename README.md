# Unicode Number Fonts Cheat Sheet & Codepoint Reference

A concise developer & creator reference for **Unicode number fonts** (`𝟎–𝟗`, `𝟘–𝟡`, `①–㊿`, `⁰–⁹`, `Ⅰ–Ⅻ`, `½–⅞`, and `𝍸`), covering exact UTF-32 codepoint offsets, surrogate-pair handling in JavaScript, and cross-platform rendering notes for iOS, Android, Windows, macOS, Instagram, TikTok, Discord, and Notion.

> **Interactive Browser Generator (64+ Styles):** [FontNumbers — Copy & Paste Number Fonts Generator](https://fontnumbers.com/)

---

## 1. Mathematical Alphanumeric Digits (`U+1D7CE` – `U+1D7FF`)

Unlike standard ASCII digits (`0x30`–`0x39`), Mathematical Alphanumeric digits live in the Supplementary Multilingual Plane (SMP) and each occupy **contiguous 10-character blocks**, making programmatic conversion trivial with `String.fromCodePoint()`.

| Style Name | Sample (`0–9`) | Start Codepoint (`0`) | UTF-16 Length / Digit | Live Tool |
| :--- | :--- | :--- | :--- | :--- |
| **Math Bold Serif** | `𝟎𝟏𝟐𝟑𝟒𝟓𝟔𝟕𝟖𝟗` | `U+1D7CE` | 2 code units | [Bold & Gothic Number Fonts](https://fontnumbers.com/bold-gothic-numbers) |
| **Double-Struck (Blackboard)** | `𝟘𝟙𝟚𝟛𝟜𝟝𝟞𝟟𝟠𝟡` | `U+1D7D8` | 2 code units | [Bold & Gothic Number Fonts](https://fontnumbers.com/bold-gothic-numbers) |
| **Math Sans-Serif** | `𝟢𝟣𝟤𝟥𝟦𝟧𝟨𝟩𝟪𝟫` | `U+1D7E2` | 2 code units | [Font Numbers Generator](https://fontnumbers.com/) |
| **Math Sans-Serif Bold** | `𝟬𝟭𝟮𝟯𝟰𝟱𝟲𝟳𝟴𝟵` | `U+1D7EC` | 2 code units | [Bold & Gothic Number Fonts](https://fontnumbers.com/bold-gothic-numbers) |
| **Math Monospace** | `𝟶𝟷𝟸𝟹𝟺𝟻𝟼𝟽𝟾𝟿` | `U+1D7F6` | 2 code units | [Gaming Number Tags](https://fontnumbers.com/gaming-number-tags) |
| **Fullwidth (Vaporwave)** | `０１２３４５６７８９` | `U+FF10` | 1 code unit | [Cute Number Fonts](https://fontnumbers.com/cute-number-fonts) |

---

## 2. Superscript & Subscript Digits (Non-Contiguous Legacy Pitfall)

A classic Unicode gotcha: superscript `¹`, `²`, and `³` were inherited from ISO-8859-1 (`Latin-1 Supplement`), while `⁰` and `⁴–⁹` live in the `Superscripts and Subscripts` block (`U+2070`–`U+2089`). Never add a linear offset for superscripts—always use a lookup table.

| Type | Characters (`0–9`) | Codepoints | Dedicated Tool |
| :--- | :--- | :--- | :--- |
| **Superscript** | `⁰ ¹ ² ³ ⁴ ⁵ ⁶ ⁷ ⁸ ⁹` | `U+2070`, `U+00B9`, `U+00B2`, `U+00B3`, `U+2074`–`U+2079` | [Superscript & Subscript Numbers](https://fontnumbers.com/superscript-subscript-numbers) |
| **Subscript** | `₀ ₁ ₂ ₃ ₄ ₅ ₆ ₇ ₈ ₉` | `U+2080`–`U+2089` (contiguous) | [Superscript & Subscript Numbers](https://fontnumbers.com/superscript-subscript-numbers) |

---

## 3. Enclosed Circled Numbers (`⓪` to `㊿` & Solid `⓿` to `⓴`)

Multi-digit integers from `1` to `50` map to single enclosed glyphs across three separate Unicode blocks:

- **White Circled `0`:** `⓪` (`U+24EA`)
- **White Circled `1–20`:** `① ② ③ ④ ⑤ ⑥ ⑦ ⑧ ⑨ ⑩ ⑪ ⑫ ⑬ ⑭ ⑮ ⑯ ⑰ ⑱ ⑲ ⑳` (`U+2460`–`U+2473`)
- **White Circled `21–35`:** `㉑ ㉒ ㉓ ㉔ ㉕ ㉖ ㉗ ㉘ ㉙ ㉚ ㉛ ㉜ ㉝ ㉞ ㉟` (`U+3251`–`U+325F`)
- **White Circled `36–50`:** `㊱ ㊲ ㊳ ㊴ ㊵ ㊶ ㊷ ㊸ ㊹ ㊺ ㊻ ㊼ ㊽ ㊾ ㊿` (`U+32B1`–`U+32BF`)
- **Negative / Black Circled `0`:** `⓿` (`U+24FF`)
- **Dingbat Negative Sans `1–10`:** `➊ ➋ ➌ ➍ ➎ ➏ ➐ ➑ ➒ ➓` (`U+278A`–`U+2793`)
- **Negative Circled `11–20`:** `⓫ ⓬ ⓭ ⓮ ⓯ ⓰ ⓱ ⓲ ⓳ ⓴` (`U+24EB`–`U+24F4`)

Auto-number multi-line step lists online: [Circled Numbers ①–㊿ & Step List Formatter](https://fontnumbers.com/circled-numbers)

---

## 4. Roman Numerals, Tally Marks & Vulgar Fractions

- **Roman Numeral Glyphs (`U+2160`–`U+217F`):** Uppercase `Ⅰ Ⅱ Ⅲ Ⅳ Ⅴ Ⅵ Ⅶ Ⅷ Ⅸ Ⅹ Ⅺ Ⅻ Ⅼ Ⅽ Ⅾ Ⅿ` and lowercase `ⅰ ⅱ ⅲ ⅳ ⅴ ⅵ ⅶ ⅷ ⅸ ⅹ ⅺ ⅻ ⅼ ⅽ ⅾ ⅿ` -> [Roman Numeral Font & Date Converter](https://fontnumbers.com/roman-numeral-fonts)
- **Vulgar Fractions:** `½ ⅓ ⅔ ¼ ¾ ⅕ ⅖ ⅗ ⅘ ⅙ ⅚ ⅐ ⅛ ⅜ ⅝ ⅞ ⅑ ⅒` -> [Tally Marks & Counting Symbols](https://fontnumbers.com/tally-marks-counting-symbols)
- **Counting Rod & Tally Marks (`U+1D360`–`U+1D378`):** `𝍷 𝍸` -> [Tally Marks & Counting Symbols](https://fontnumbers.com/tally-marks-counting-symbols)
- **Aesthetic Bio & Date Frames (`11:11`, Birthdays):** [Birthday & Aesthetic Date Bio Styler](https://fontnumbers.com/aesthetic-date-bio-styler)

---

## 5. Zero-Dependency JavaScript / TypeScript Converter

```js
const DIGIT_MAPS = {
  mathBold: 0x1d7ce,
  doubleStruck: 0x1d7d8,
  sansBold: 0x1d7ec,
  monospace: 0x1d7f6,
  fullwidth: 0xff10,
};

const SUPERSCRIPTS = ['⁰', '¹', '²', '³', '⁴', '⁵', '⁶', '⁷', '⁸', '⁹'];
const SUBSCRIPTS = ['₀', '₁', '₂', '₃', '₄', '₅', '₆', '₇', '₈', '₉'];

export function convertNumberFont(input, style = 'sansBold') {
  return String(input).replace(/[0-9]/g, (d) => {
    const n = Number(d);
    if (style === 'superscript') return SUPERSCRIPTS[n];
    if (style === 'subscript') return SUBSCRIPTS[n];
    const base = DIGIT_MAPS[style] ?? DIGIT_MAPS.sansBold;
    return String.fromCodePoint(base + n);
  });
}

// Example: convertNumberFont("2026", "doubleStruck") -> "𝟚𝟘𝟚𝟞"
```

---

## License

MIT — Feel free to copy tables or snippets into your documentation, design systems, or social tools. For instant browser copy-and-paste across 64+ styles, visit **[fontnumbers.com](https://fontnumbers.com/)**.
