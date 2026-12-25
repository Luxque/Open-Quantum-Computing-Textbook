# Open Quantum Computing Textbook

## Project Description

> An open textbook for quantum computing theory and its applications.

In recent years, there has been a huge increase in demand for more computing power, but the limit of classical computing is within our sight.
Despite the sophisticated nature of quantum mechanics, quantum computing, a computation method leveraging quantum phenomena such as superposition and entanglement, is recognized as a computing method to bypass some of such problems.
Unfortunately, due to the fact that quantum computers are the product of multiple disciplines, learning resources are immense yet limited for beginners to an extent.
This textbook will cover the foundational theories behind quantum computers, what they promise, what they cannot do, and their applications, bridging the gap between newcomers and researchers.
We aim to build a welcoming environment for everyone.

## Read the Book

You can read the book by visiting [here](https://luxque.github.io/OQCT/).
The textbook is hosted by [GitHub Pages](https://docs.github.com/en/pages).

## Ask Questions

If you have questions regarding the contents of the book, please go to the [Discussions](https://github.com/Luxque/Open-Quantum-Computing-Textbook/discussions) tab and ask your questions in the [Q&A](https://github.com/Luxque/Open-Quantum-Computing-Textbook/discussions/categories/q-a) category.
If you are having technical issues, please create an issue at the [Issues](https://github.com/Luxque/Open-Quantum-Computing-Textbook/issues) tab of this repository following the preset format.

## Table of Contents

* The Beginning of Quantum Computing
    * Introduction
        * About This Book
            * Preface
            * Acknowledgements
            * Notations
            * Chapter Dependency
        * Getting Started
            * Thinking and Learning
            * Quantum Computing Tools
            * Helpful Websites
* The Theory of Quantum Computing
    * Foundational Mathematics
    * Foundational Computer Science
    * Foundational Quantum Physics
    * Foundational Quantum Computing
    * Advanced Mathematics
    * Advanced Computer Science
    * Advanced Quantum Physics
* The Application of Quantum Computing
    * Quantum Optimization
    * Quantum Machine Learning
    * Quantum Error Correction & Mitigation
    * Quantum Networking & Communication
    * Quantum Programming Languages
    * Quantum Software Verification
    * Quantum Cryptography
    * Quantum Chemistry
    * Quantum Cognition
    * Quantum Finance
    * Quantum Music & Art
    * Topological Quantum Computing
* The Future of Quantum Computing
    * Implementation of Quantum Computers
    * Ethics of Quantum Computing
    * Now and Beyond

## Features

This textbook aims to provide educational content for anyone with different backgrounds.
The core features listed below are implemented to support reader experience and preserve academic rigor.
Please note that the features with a warning sign (⚠️) denote that the feature is not fully implemented.
Any high-quality assistance to fully implement those features is always welcomed.

### ✅ Open Environment

The main goal of this project is to provide free educational content and spread knowledge.
Anyone with a shallow understanding of quantum computing must be able to access this textbook, and researchers with different backgrounds can find errors and suggest new topics to be covered by the textbook.
This open environment will make quantum computing more accessible and eventually more contributors to the entire quantum computing community.

### 🚧 Official PDF Edition

> ⚠️ This feature is not implemented yet!

The official PDF edition will feature the exact copy of the web version textbook, freshly rendered in $\LaTeX$.
The PDF will be available in this repository to download.
Some animated videos will be replaced by TikZ diagrams.
You are more than welcome to print the PDF in a printing shop for personal use.

### 🚧 Proof Verification

> ⚠️ This feature is not implemented yet!

We must formally verify the proofs written in this textbook in order to provide mathematically rigorous reasoning.
For formal verification, [Lean 4](https://github.com/leanprover/lean4) will be used.
Any feedback on proofs written in plain English and the Lean code will be highly appreciated.

### 🚧 Interactive Environment

> ⚠️ This feature is not implemented yet!

Sometimes a single piece of text alone cannot provide the big picture of some mathematical concept at once.
[MANIM](https://github.com/manimCommunity/manim) provides an astonishing set of tools for creating animations to build intuitive foundations.
If possible, interactive applets powered by [GeoGebra](https://www.geogebra.org/) will also be provided in the web version of the textbook.

### 🚧 Custom Theme

> ⚠️ This feature is not implemented yet!

By default, [mdBook](https://github.com/rust-lang/mdBook) provides several themes by default: Light, Rust, Coal, Navy, and Ayu.
On top of those, to make this textbook more unique and distinctive, a new color scheme, *Quantum*, will be added.

## Technology Stack

* [Manim](https://www.manim.community/): Python-based animation tool for mathematical visuals.
* [mdBook](https://github.com/rust-lang/mdBook): Utility for rendering book contents written in Markdown to HTML.
    * [mdBook-KaTeX](https://github.com/lzanini/mdbook-katex): Preprocessor that allows using $\KaTeX$ in mdBook.
    * [mdBook-Langtabs](https://github.com/nx10/mdbook-langtabs): Preprocessor that allows putting multiple language tabs in a single code block.

## Contribution

We welcome your feedback and contributions.
As this textbook is expected to cover various topics of quantum computing with academic rigor, any kind of assistance and support will be highly appreciated.
Before you start working on your contribution, please review the [contribution manual](./CONTRIBUTING.md) and [code of conduct](./CODE_OF_CONDUCT.md).

## License

This repository is dual-licensed.
Please refer to the corresponding licenses for different components of the repository.

### Code

Any source code that resides outside [`text/`](./text/) and [`figure/`](./figure/) is licensed under the [MIT License](https://mit-license.org/).

You may:
* **Commercial Use**: The licensed material and derivatives may be used for commercial purposes;
* **Private Use**: The licensed material may be used and modified in private;
* **Modify**: The licensed material may be modified; &
* **Distribute**: The licensed material may be distributed.

Only under the following condition: 
* **License and Copyright Notice**: A copy of the license and copyright notice must be included with the licensed material.

### Font

The website version of this textbook uses Noto Serif, which is licensed under [SIL Open Font License Version 1.1](https://openfontlicense.org/open-font-license-official-text/).
Since the repository (including source and web host) does not contain the font files, the full official text of the license is not added to this repository.
To review what you can do with OFL fonts, please read the [Using OFL fonts](https://openfontlicense.org/how-to-use-ofl-fonts/) page on the official [SIL Open Font License](https://openfontlicense.org/) website.

### Text

The main textbook content is licensed under the [Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/).

You may:
* **Share**: Copy and redistribute the material in any medium or format; &
* **Adapt**: Remix, transform, and build upon the material for any purpose, even commercially;

Only under the following conditions:
* **Attribution**: You must give appropriate credit, provide a link to the license, and indicate if changes were made; &
* **Share Alike**: If you remix, transform, or build upon the material, you must distribute your contributions under the same license as the original.

For more details, please consult the [license deed](https://creativecommons.org/licenses/by-sa/4.0/deed.en) and the [full legal text](https://creativecommons.org/licenses/by-sa/4.0/legalcode.en).

![CC BY-SA 4.0](https://licensebuttons.net/l/by-sa/3.0/88x31.png)
