<img width="1000" alt="image" src="./Pictures/banner.jpg" />

# AI Keyboard<img width="100" height="100" alt="image" src="./Pictures/Image_w3aatbw3aatbw3aa%20512x512.png" />

> An Android input method that pairs an AI model with streamlined character and word selection to assist users with reference phrases across different scenarios.

## Open Source
`public_AI Keyboard` provides the sanitized open-source codebase and documentation for AI Keyboard. It retains the core Android application, scenario/dictionary/symbol configurations, localization resources（ values and values-zh-rTW ）, and build scripts while excluding build caches, prebuilt native libraries, and local data; model binary files are not included.

•GitHub  

https://github.com/Err0x404/AI-Keyboard/tree/main/public_AI%20Keyboard

• ZIP

https://github.com/Err0x404/AI-Keyboard/releases/tag/public_AI_Keyboard

---
## HOW TO DOWNLOAD

• GitHub Releases (Recommended)

[https://github.com/Err0x404/AI-Keyboard/releases](https://github.com/Err0x404/AI-Keyboard/releases)

---

# Privacy Policy and Terms of Service — AI Keyboard 

## 1. Privacy Policy

* **On-Device & Offline Operation**: Powered by an offline model without relying on cloud quotas; depending on the release version, the model may be bundled at install time or require additional download.
* **Data Handling**: Candidate processing and on-device inference run locally without relying on external cloud servers for account sign-in or cloud quota billing. However, because any input method interacts with the operating system's input framework, please avoid entering highly confidential or sensitive personal data during testing or use.
* **Third-Party Components & Platform**: This application runs on Android and integrates open-source and on-device inference components, each governed by device permissions and its respective license or terms of use.

## 2. Terms of Service and Usage Notice

* **Reference Only**: Suggestions provided by AI scenarios and models are for reference only.
* **Evaluation & Responsibility**: Users have a duty to carefully evaluate text before sending it. Users remain responsible for their wording and are not exempt from responsibility simply because AI was used.
* **Suggestion Availability**: When you copy text or type, built-in features may provide reference suggestions, which may be inaccurate, erroneous, or unavailable when no suitable suggestion applies.
* **Disclaimer of Warranties & Limitation of Liability**: This software and related materials are provided "AS IS" and "AS AVAILABLE," without warranties of any kind, express or implied, including without limitation warranties of merchantability, fitness for a particular purpose, accuracy, completeness, or non-infringement. To the fullest extent permitted by applicable law, the author or provider shall not be liable for any direct, indirect, incidental, special, or consequential damages arising out of or relating to the use or inability to use the software.
* **Lawful Use**: You agree to use this software and any model outputs lawfully and not for illegal acts, infringement, fraud, harassment, violation of others' rights, or uses prohibited by applicable model terms.

## 3. Copyright and Source Notice

This project's own source code is licensed under **GPL-3.0-only**. 

Note that this public repository's open-source release contains the project's source code and necessary configuration/assets rather than the complete source code of every integrated third-party dependency; 
obtaining or building a full source distribution still requires retrieving the upstream source code of the applicable third-party components and build dependencies. 

Third-party components, dictionaries, and AI models included or used with this project remain governed by their respective licenses or terms of use, 
which are not altered by this project's GPL-3.0 license.

- **Project-Authored & Created Content**: Code, scenarios, candidate/phrase/symbol entries, and custom graphics created for this project are project content unless an external source is noted.
- **On-Device Operation**: Powered by an offline model without relying on cloud quotas; depending on the release version, the model may be bundled at install time or require additional download.
- **librime**: RIME Developers; **BSD-3-Clause**. Used for Bopomofo/Pinyin composition and candidate handling.
- **Rime Bopomofo, Terra Pinyin, Prelude, and Essay**: RIME Developers; upstream license is **LGPL-3.0**. Essay provides Chinese vocabulary candidate data.
- **CC-CEDICT**: MDBG / CC-CEDICT; **CC BY-SA 3.0**. Used in accordance with attribution and ShareAlike terms.
- **OpenCC**: BYVoid and contributors; **Apache-2.0**. Used for script conversion.
- **Rime Native Static Dependencies**: Native builds include components such as `spdlog` (MIT), `yaml-cpp` (MIT), `LevelDB` (BSD-3-Clause), `marisa-trie` (BSD-2-Clause or LGPL-2.1-or-later), `Boost` (BSL-1.0), and `OpenCC` (Apache-2.0) under their respective licenses.
- **llamacpp-kotlin and llama.cpp**: `llamacpp-kotlin` is licensed under **Apache-2.0**, and `llama.cpp` under **MIT**, for on-device inference integration.
- **Gemma 3 1B IT Q4_K_M**: Google Gemma model governed by the **Gemma Terms of Use**, not GPL; quantized GGUF release sourced from Unsloth.
- **Android / AndroidX / Jetpack Compose / Kotlin**: Platform and UI libraries governed by their respective licenses (commonly **Apache-2.0**).

