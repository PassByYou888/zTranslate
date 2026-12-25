# zTranslate

> **Z-series open-source navigation**: this project is part of the Z-series open-source ecosystem. Project entry [zpascal.net](https://zpascal.net/) · Capability and download overview [zpascal.net](https://zpascal.net/) · Desktop workbench [Z-Studio](https://zpascal.net/zstudio.html) · GitHub [@PassByYou888](https://github.com/PassByYou888) · Feedback [Issues](https://github.com/PassByYou888/zTranslate/issues)

> Chinese version: [README.md](README.md) | English version: [README_en.md](README_en.md)

## License

> **Development philosophy: human-centered, AI-assisted.** All of Lao Zhang's projects follow this principle: without AI, people can still competently take over and continue the existing development. For example, you can take a repository's code and carry on development completely independently of AI, relying on the source code, documentation and standard engineering workflows; AI is a force that accelerates development, not a barrier to taking over a project.

zTranslate is released under the Apache 2.0 license.

---

## Introduction

Automatic internationalization of Delphi / Lazarus form text: `.dfm`, `.fmx`, `.lfm`.

Automatic internationalization of Delphi / FPC source code: `.pas`, `.inc`, `.dpr`, `.pp`.

Automatic internationalization of C source code: `.c`, `.cpp`, `.cc`, `.cs`, `.h`, `.hpp`.

Supports automated proofreading.

Fully customizable translation content and visual translation operations.

Supports automated batch translation based on the Baidu Translate engine.

Supports exporting translated content as text so outsourced staff can do the localization work.

A safe error-correction system that never damages the source code.

Full zDB database support minimizes Baidu Translate API calls and saves a lot of cost.

A full zDB remote update system: if you are not satisfied with Baidu Translate quality you can edit it yourself, with one-click save and fetch.

---

## C++ / C / Pascal projects are all fully tested

Measured on the Unreal 4.0 engine: 14 million lines of code translated, and the build passes.

Measured on all of Delphi's built-in VCL and FMX code: translated, and the build passes.

Measured on all of FPC's built-in FCL and LCL code: translated, and the build passes.

Measured on all of DIOCP's code: translated, and the build passes.

Measured on all of CrossSocket's code: translated, and the build passes.

C# projects are not tested yet.

Java projects are not supported yet.

---

## Build

Building zTranslate requires the ZServer4D main project:
https://github.com/PassByYou888/ZServer4D

[zTranslate build guide](https://github.com/PassByYou888/zTranslate/blob/master/Document/zTranslate%E7%BC%96%E8%AF%91%E6%8C%87%E5%8D%97.pdf)

Prebuilt executable packages:
https://github.com/PassByYou888/zTranslate/releases

---

## Usage

**Note: for Baidu Translate you must edit `baidu.cfg`; open the file and follow the instructions inside.**

[Guide to internationalizing open-source projects](https://github.com/PassByYou888/zTranslate/blob/master/Document/%E4%BD%BF%E7%94%A8zTranslate%E5%B0%86%E6%9C%AC%E5%9C%9F%E9%A1%B9%E7%9B%AE%E8%87%AA%E5%8A%A8%E6%9B%B4%E6%8D%A2%E4%B8%BA%E5%9B%BD%E9%99%85%E9%A1%B9%E7%9B%AE.pdf)

[How to match the Origin Filter and Translation Filter in the proofreading editor](https://github.com/PassByYou888/zTranslate/blob/master/Document/%E6%A0%A1%E5%AF%B9%E7%BC%96%E8%BE%91%E7%8E%AF%E5%A2%83%E4%B8%AD%E7%9A%84Origin%20Filter%E5%92%8CTranslateion%20Filter%E5%8C%B9%E9%85%8D%E7%94%A8%E6%B3%95.pdf)

---

## Update notes

### 2019-10

Baidu Translate API update: because Baidu limits translation frequency to once per second, the Baidu remote API call mechanism was updated accordingly; prebuilt executables can be found on the Releases page.

### 2019-4

Fixed an encoding bug in remark text.

### 2018-2-18

Lazarus `.lfm` support.

Fixed UTF-8 based multilingual code-file support (Japanese, Russian, Korean, German, French).

### 2018-2-14

New machine-translation options: translate selected items only, translate checked items only, translate everything.

Origin Filter in the proofreading editor now supports `:` to show only checked items.

### 2018-2-13

Added support for Unix/Linux line endings without `\r` (#13).

Added match expressions in the proofreading editor.

Fixed Undo in the proofreading editor.

`.dpr` files can be added directly from the zTranslate start page.

For big machine-translation jobs you can finally take a tea break: large projects no longer stop mid-way; if a job stops, the system reconnects automatically and resumes the job after reconnecting, just like mobile apps and games.

During large machine-translation jobs, the QuickTranslate window opened with F12 can insert straight into the translation queue without waiting.

During large machine-translation jobs, the translation status bar scrolls automatically and the black console window scrolls out the translation results.

### 2018-2-12

Added Delphi / DFM / FMX support.

Fixed the QuickTranslate "fixed" option not updating the cache server.

All code editors now use memo instead of the previous synedit.

----------

Please do not contact the author directly.

For questions about zTranslate, join the mutual-help QQ group 490269542.

by.qq600585
2018-2

---

## Project dependencies

- Toolchains, third-party components, models and other dependencies needed for building and running are described in the sections above.
- Related repositories and projects: [ZServer4D](https://github.com/PassByYou888/ZServer4D).

---

## Technology Systems

Classified by source files:

- AI (S17)
- Toolchain and release tooling (S20)

---

## Code Statistics

- Code lines (non-empty, non-comment): 1,856
- Physical lines: 2,161
- Code files: 7
- Language breakdown: Pascal 1,845 lines (99.4%); Shell/Bat/PS 11 lines (0.6%)
- Counting rules: code lines are non-empty, non-comment lines; binaries and form/project descriptor files are excluded.

---

## Hypothetical AI Regeneration Cost Estimate

> Note: This repository was not necessarily written entirely by AI; much of the code may be human-written. The figures below are only a hypothetical budget for regenerating the entire codebase with AI from scratch, not actual expenses. Based on December 2026 API list prices (1 USD ≈ 7.1 CNY), assuming daytime work (no DeepSeek off-peak discount) and, based on statistical estimates, an average of 3 or more failed attempts per project; here we conservatively assume 3 failures (1 success + 3 failed retries = 4 attempts in total), with 5x source tokens for input and 2x for output per attempt, excluding caching and Batch discounts.
>
> No project is conjured out of thin air: every project is built through repeated failures, setbacks, and retries, which is the normal way an AI agent develops software. Before agents and the AI era became mainstream, the author also frequently overturned his own designs and architectures; each overturn was a step forward, and each overturn meant starting over from scratch. Traces of this evolution can be seen in projects such as ZServer4D and in the path from ZNet to ZNetV2.

- Source size: about 19,218 tokens (estimated at 3.34 characters/token)
- Estimated token consumption: about 384,360 input tokens, about 153,744 output tokens
- DeepSeek (deepseek-v4-pro daytime): about ¥7.61 ($1.07)
- Claude (Claude Sonnet 5.5/5.6): about ¥16.37 ($2.31)
- GPT (GPT-6.2 Sol): about ¥16.37 ($2.31)

---

## Screenshots

- ** DFM/FMX format translation support **

![3](https://github.com/PassByYou888/zTranslate/raw/master/3.JPG)

- ** DFM/FMX format proofreading **

![2](https://github.com/PassByYou888/zTranslate/raw/master/2.JPG)

- ** C# / C++ / C support **
![4](https://github.com/PassByYou888/zTranslate/raw/master/4.JPG)

- ** About **

![1](https://github.com/PassByYou888/zTranslate/raw/master/1.jpg)

---

## Licensing and legal risk self-assessment checklist

> This checklist is an engineering self-assessment. It is not legal advice and does not warrant clean title; read the root `LICENSE`, `THIRD_PARTY_NOTICES.md` and `LICENSES/` before use or distribution.

- **Root license**: Apache-2.0 (see the root `LICENSE`); third-party components retain their own licenses.
- **Source redistribution**: keep the root `LICENSE`, copyright notices, source-file headers and third-party license notices; when modifying third-party files, keep the original notices and state the changes.
- **Binary and model distribution**: ship this repository's license and third-party notices with the package; if Release assets contain third-party libraries or models, attach their full license texts and attribution as required upstream.
- **Commercial / closed-source distribution**: check the attribution, source-code availability, patent and redistribution obligations of the root license and every third-party license.
- **Patents and standards**: where codecs, algorithms, models or industry standards are involved, the repository license grants no patent license; perform your own FTO / patent assessment before commercial distribution.
- **No warranty**: the software is provided "as is", without warranties of merchantability, fitness for a particular purpose or non-infringement; use at your own risk.
- **Conclusion**: if you cannot accept any residual risk above, replace the relevant components, obtain a license, or stop using or distributing the project.

## About the author

**Lao Zhang (QQ: 600585)** — independent developer (PassByYou888), long-time maintainer of the Z-series open-source projects. Projects and feedback: <https://github.com/PassByYou888>.
