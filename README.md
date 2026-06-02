# Clementinum IV C 3

<center>
  <img src="preview.png" alt="Clementinum IV C 3 Font Preview" width=“450">
</center>

`Clementinum IV C 3` is a digital revival font meticulously crafted from a 15th-century medieval manuscript. Based on historical handwriting housed in the National Library of the Czech Republic (Národní Knihovna České Republiky), this typeface captures the authentic weight, rhythm, and character of late-medieval Bohemian script.

---

## Origin

The font is a direct typographic reconstruction based on the manuscript shelfmark:
> **Praha, Národní Knihovna České Republiky, IV C 3**

Housed in the historic **Clementinum** complex in Prague, the source text represents a classic Central European *Bastarda*—a script that balances the formal structure of textualis with the fluid, expressive strokes of cursive hands.

---

## Features

* **Authentic Textures:** Faithfully captures the heavy ink flow, sharp angles, and ligatures of 15th-century scribes.
* **Historical Accuracy:** Built directly from archival manuscript analysis to ensure true medieval letterforms rather than modern stylized approximations.
* **OpenType Layout:** Includes deep OpenType support with historical ligatures (`liga`), contextual alternates (`clig`), and specialized stylistic sets (`ss01`, `ss02`) to replicate authentic scribal variations.

---

## Installation & Usage

### 1. Installation
To install the font on your system, locate `ClementinumIVC3-Regular.ttf` in this repository:
* **Windows:** Right-click `ClementinumIVC3-Regular.ttf` and select **Install**.
* **macOS:** Double-click `ClementinumIVC3-Regular.ttf` and click **Install Font** in Font Book.
* **Linux:** Copy the `.ttf` file to `~/.local/share/fonts/` and run `fc-cache -f -v`.

### 2. Graphic Design (Adobe Suite / Figma)
To get the most out of **Clementinum IV C 3**, ensure **OpenType Features** (Standard Ligatures, Discretionary Ligatures, and Stylistic Alternates) are enabled in your software's character panel to reveal the contextual medieval connections.

### 3. Web Implementation
```css
@font-face {
  font-family: 'Clementinum IV C 3';
  src: url('ClementinumIVC3-Regular.ttf') format('truetype');
  font-weight: normal;
  font-style: normal;
}

.medieval-text {
  font-family: 'ClementinumIVC3-Regular', serif;
  font-variant-ligatures: common-ligatures discretionary-ligatures;
  font-feature-settings: "liga" on, "dlig" on, "clig" on;
}

```

---

## Repository Structure

* `ClementinumIVC3.glyphs` — The original source file (Glyphs app format) for font developers and modifiers.
* `desktop/` — Contains `ClementinumIVC3.ttf` for standard operating system installation and graphic design software.
* `web/` — Contains `ClementinumIVC3.woff` and `ClementinumIVC3.woff2` compressed formats optimized for web development.
* `README.md` — This project documentation file.
* `LICENSE.md` — The full legal code for the CC BY-NC-SA 4.0 license.

---

## License

This project is licensed under the **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)** License. 

For the complete legal text, please refer to the dedicated [LICENSE.md](LICENSE.md) file in this repository.

<details>
<summary><b>Click to expand License Summary & Terms</b></summary>

### You are free to:
* **Share** — Copy and redistribute the material in any medium or format.
* **Adapt** — Remix, transform, and build upon the material.
The licensor cannot revoke these freedoms as long as you follow the license terms.

### Under the following terms:
* **Attribution** — You must give appropriate credit, provide a link to the license, and indicate if changes were made. You may do so in any reasonable manner, but not in any way that suggests the licensor endorses you or your use.
* **NonCommercial** — You may not use the material for commercial purposes.
* **ShareAlike** — If you remix, transform, or build upon the material, you must distribute your contributions under the same license as the original.

### Important Note on Commercial Use
"Commercial use" includes, but is not limited to: 
* Selling the font files or derivative font modifications.
* Including the font files in commercial software, mobile apps, or video games.
* Utilizing the typeface in commercial branding, business logos, or paid advertising campaigns.
* Utilizing it in printed books, physical media, or merchandise intended for sale.

Educational, academic research, archival preservation, and personal creative projects are entirely free and encouraged under this license.
</details>