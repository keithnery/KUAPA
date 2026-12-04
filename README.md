<p align="center">
  <img src="assets/logo.png" alt="KUAPA" width="220">
</p>

## Overview

Small translator for Brazilian indigenous languages

Created to help preserve endangered native languages

Works on desktop and mobile

## How to Use

* **Access online:** Open the [KUAPA website](https://keithnery.github.io/KUAPA/) directly in your browser.
* **Select the language:** Choose the source language (**Tupi Potiguara** or **Yaathe**) and target language (**Portuguese** or **English**).
* **Type the full input:** Write the complete word, term, or phrase you want to translate — the translation only appears once you type it in full.
* **Run locally (optional):** Clone or download this repository and serve it using a local web server (such as VS Code's *Live Server* or `python -m http.server`) so `.json` dictionary files load properly in the browser.

> [!TIP]
> Try tapping the logo on the website

## Project structure

```
KUAPA/
├── assets/
│   ├── favicon.png
│   ├── logo.png
│   ├── mata.mp3
│   └── pattern.png
├── .gitignore
├── LICENSE
├── README.md
├── dictionary.json
├── index.html
├── script.js
└── style.css
```

## Changelog

### [v1.0.0] - 2026-11

* First web-based release unifying the translators into a single website and removing standalone program files
* Uses `.json` data files to store translations, with a very small set of terms and expressions available so far (to be expanded along with new languages)

### [v0.2.0] - 2026-06

* Added translator for simple terms and expressions in Tupi Potiguara, with support for English and Portuguese.

### [v0.1.0] - 2026-04

* Initial release
* Word-based Yaathe-to-Portuguese translator
* Sentence-based Tupi Potiguara-to-Portuguese-and-English translator
* Limited vocabulary and features for now
