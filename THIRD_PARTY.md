# Third-party notices

Movnyk includes the following components in its Windows package.

* [Roboto Condensed](https://github.com/google/fonts/tree/main/ofl/robotocondensed), Copyright 2011 The Roboto Project Authors. See licenses/RobotoCondensed-OFL.txt for the SIL Open Font License 1.1.
* Electron 45.8.2 (MIT) and its bundled Chromium, Node.js and media components. See LICENSE and LICENSES.chromium.html beside Movnyk.exe and the [upstream distribution](https://github.com/electron/electron/releases/tag/v45.8.2).
* [Bergamot Translator](https://github.com/browsermt/bergamot-translator) via [@browsermt/bergamot-translator 0.4.9](https://www.npmjs.com/package/@browsermt/bergamot-translator/v/0.4.9). Distributed unchanged, MPL 2.0. See licenses/MPL-2.0.txt and the upstream [Wasm module source](https://github.com/browsermt/bergamot-translator/tree/main/wasm/module).
* [cld3-asm 4.0.0](https://www.npmjs.com/package/cld3-asm/v/4.0.0), MIT, with its license in resources/app/node_modules/cld3-asm/LICENSE. Includes [CLD3](https://github.com/google/cld3), Apache 2.0, see licenses/Apache-2.0.txt.
* Go runtime and standard library, see licenses/Go.txt. The installer uses [xz 0.5.18](https://github.com/ulikunitz/xz/tree/v0.5.18), see licenses/XZ.txt.
* [llama.cpp b13815](https://github.com/ggml-org/llama.cpp/releases/tag/b13815) for Windows x64, MIT, unchanged server binaries and CPU/Vulkan backends. See licenses/llama.cpp-MIT.txt, licenses/llama.cpp-jsonhpp.txt, licenses/llama.cpp-shaderc.txt and resources/hy/LICENSE-LLVM-OpenMP. The server requires the [Microsoft Visual C++ x64 runtime](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist).

Translation models are downloaded on demand. Bergamot uses [Mozilla Remote Settings](https://firefox.settings.services.mozilla.com/v1/buckets/main/collections/translations-models/records) and the [Mozilla translation models project](https://github.com/mozilla/firefox-translations-models). The optional [Tencent Hy-MT3 1.8B Q4_K_M model](https://huggingface.co/tencent/Hy-MT3-1.8B-GGUF/tree/02969629feae5b30a9c084179517a5de188f8862) is distributed under [Apache 2.0](https://huggingface.co/tencent/Hy-MT3-1.8B-GGUF/blob/02969629feae5b30a9c084179517a5de188f8862/LICENSE.txt). Neither Windows package includes model weights. OpenAI is an optional external service.

World of Warcraft is a trademark of Blizzard Entertainment. Movnyk is an independent project.
