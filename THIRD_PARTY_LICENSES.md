# Third-party licenses

Jinson contains, downloads or works with the things below, which others made. Each keeps its own license, and each license
applies only to what it covers. This list is for Jinson 0.3.4 on Linux, Windows and macOS.

**For use at work:** nothing in Jinson, and nothing it needs, forbids commercial use or needs a license you have to pay for.
Attribution is what these licenses ask for, and this list gives it. **Some of the [voices for other languages](#voices-for-other-languages),
which you choose yourself, limit commercial use.** Jinson neither downloads nor uses one of these before you agree to its license. If you pass Jinson's downloads on to others, their terms for that apply to you: for
quickai-voice, the GPL. The AI you connect is another matter: see
[Commercial use](https://github.com/everybodyai/jinson/blob/main/COMMERCIAL_USE.md).

- [In Jinson](#in-jinson): the font, the logos, code from QuickAI and TinyASR
- [Downloaded by Jinson](#downloaded-by-jinson): the programs and models it hears and speaks with
- [Voices for other languages](#voices-for-other-languages), if you choose some
- [Inside the downloaded programs](#inside-the-downloaded-programs): what those are made from in turn
- [Used if you have them](#used-if-you-have-them): programs that are not part of Jinson
- [Rust libraries](THIRD_PARTY_LIBRARIES.md), in a file of their own: what Jinson's programs are built from, with all license texts

## In Jinson

### Ubuntu Sans

The font of Jinson's window, unchanged, under the Ubuntu Font Licence 1.0. Copyright 2011, 2022, 2023 Canonical Ltd. Ubuntu and Canonical are registered trademarks of Canonical Ltd.

```
-------------------------------
UBUNTU FONT LICENCE Version 1.0
-------------------------------

PREAMBLE
This licence allows the licensed fonts to be used, studied, modified and
redistributed freely. The fonts, including any derivative works, can be
bundled, embedded, and redistributed provided the terms of this licence
are met. The fonts and derivatives, however, cannot be released under
any other licence. The requirement for fonts to remain under this
licence does not require any document created using the fonts or their
derivatives to be published under this licence, as long as the primary
purpose of the document is not to be a vehicle for the distribution of
the fonts.

DEFINITIONS
"Font Software" refers to the set of files released by the Copyright
Holder(s) under this licence and clearly marked as such. This may
include source files, build scripts and documentation.

"Original Version" refers to the collection of Font Software components
as received under this licence.

"Modified Version" refers to any derivative made by adding to, deleting,
or substituting -- in part or in whole -- any of the components of the
Original Version, by changing formats or by porting the Font Software to
a new environment.

"Copyright Holder(s)" refers to all individuals and companies who have a
copyright ownership of the Font Software.

"Substantially Changed" refers to Modified Versions which can be easily
identified as dissimilar to the Font Software by users of the Font
Software comparing the Original Version with the Modified Version.

To "Propagate" a work means to do anything with it that, without
permission, would make you directly or secondarily liable for
infringement under applicable copyright law, except executing it on a
computer or modifying a private copy. Propagation includes copying,
distribution (with or without modification and with or without charging
a redistribution fee), making available to the public, and in some
countries other activities as well.

PERMISSION & CONDITIONS
This licence does not grant any rights under trademark law and all such
rights are reserved.

Permission is hereby granted, free of charge, to any person obtaining a
copy of the Font Software, to propagate the Font Software, subject to
the below conditions:

1) Each copy of the Font Software must contain the above copyright
notice and this licence. These can be included either as stand-alone
text files, human-readable headers or in the appropriate machine-
readable metadata fields within text or binary files as long as those
fields can be easily viewed by the user.

2) The font name complies with the following:
(a) The Original Version must retain its name, unmodified.
(b) Modified Versions which are Substantially Changed must be renamed to
avoid use of the name of the Original Version or similar names entirely.
(c) Modified Versions which are not Substantially Changed must be
renamed to both (i) retain the name of the Original Version and (ii) add
additional naming elements to distinguish the Modified Version from the
Original Version. The name of such Modified Versions must be the name of
the Original Version, with "derivative X" where X represents the name of
the new work, appended to that name.

3) The name(s) of the Copyright Holder(s) and any contributor to the
Font Software shall not be used to promote, endorse or advertise any
Modified Version, except (i) as required by this licence, (ii) to
acknowledge the contribution(s) of the Copyright Holder(s) or (iii) with
their explicit written permission.

4) The Font Software, modified or unmodified, in part or in whole, must
be distributed entirely under this licence, and must not be distributed
under any other licence. The requirement for fonts to remain under this
licence does not affect any document created using the Font Software,
except any version of the Font Software extracted from a document
created using the Font Software may only be distributed under this
licence.

TERMINATION
This licence becomes null and void if any of the above conditions are
not met.

DISCLAIMER
THE FONT SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO ANY WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT OF
COPYRIGHT, PATENT, TRADEMARK, OR OTHER RIGHT. IN NO EVENT SHALL THE
COPYRIGHT HOLDER BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
INCLUDING ANY GENERAL, SPECIAL, INDIRECT, INCIDENTAL, OR CONSEQUENTIAL
DAMAGES, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF THE USE OR INABILITY TO USE THE FONT SOFTWARE OR FROM OTHER
DEALINGS IN THE FONT SOFTWARE.
```

### Code from QuickAI

Shaping text for speech, finding speech in sound, and the wake word's spelling are taken, with changes, from
[QuickAI](https://github.com/everybodyai/quickai), under the MIT License:

```
MIT License
Copyright (c) 2026 Nihal Abdul Kader

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
! What a model writes, made into what should be heard, and cut into sentences: the marks of Markdown are left out (a
! voice would read "asterisk"), a block of code is said to be there rather than read, a link is its words and an
! address its site, and a heading or an item of a list ends with a pause. `SentenceFeed` does it as an answer streams
! in, so that its first sentence can be read while the rest is written.
/ The most that is read of one answer, in characters.
/ A sentence longer than this is cut at a comma or a space, so that the voice starts before the end of a long one.
/ `raw` as it should be heard, in one line, without the symbols a voice would name.
/ `raw` as it should be heard, in one line; `symbols` keeps the symbols too (`#`, `/`, arrows, emoji…), which a voice
/ reads by their names.
/ A pause of a dash: the sentence is read in two pieces there (`dashes_as_pauses`), for the voice takes a breath
/ between pieces and hardly any at a comma. A mark of its own, never heard or shown.
/ `raw` cleaned, with the pauses of its dashes marked.
/ `raw` in the sentences it is read in, as it is written (the chat lights them in the answer): `voiced` makes each
/ what the voice is given.
/ What is carried from one line to the next: whether it is inside a block of code.
/ One whole line of Markdown as it should be heard, or nothing (a rule, a fence's inside, an empty line).
/ A dash between words is a pause: a voice reads "active - no glitches" in one breath, and a comma adds hardly any
/ (Kokoro, 0.06 s). A spaced hyphen, en or em dash, or an em dash between words, is made a comma where the sentence is
/ read in two pieces (`PAUSE`), with a breath between them (0.4 s); a hyphen inside a word or a number
/ ("well-known", "1-2") is left as it is.
/ A sentence as the voice is given it: short forms said in words ("e.g." is "for example"), an acronym spelled
/ ("APIs" is "eigh P I's", for a voice reads "API" as a word and drops the plural of "GPUs"), and the symbols left out
/ unless they are read (`symbols`).
/ Units after a number, and the words they are said as (in the plural).
/ `word` as a unit after a number, in words (`one`: after 1, in the singular), with what follows it kept.
/ Short forms and the words they are said as, matched without regard to case (with their dots, when they have some).
/ Words in capitals that are said as words, not spelled: acronyms read as words, and words written in capitals.
/ One word as it is said: a short form in words, an acronym spelled, else itself.
/ `text` without the symbols a voice reads by their names ("hash", "slash", "rightwards arrow", "grinning face"), each
/ made a space. Kept: letters and digits of every script with their marks, the marks of a sentence, quotes, brackets,
/ hyphens and dashes, and the symbols that are read as words (`% $ € £ ¥ & °`, and a slash between digits, as in 1/2).
/ At most `MAX_CHARS` characters, cut at a space, with words that say the rest was left out.
/ The sentences that end in `text`, and what is left after the last of them. A sentence ends at `.`, `!`, `?` or `…`
/ (and their marks of other scripts) before a space, unless the word is a short form (`e.g.`, `Dr.`); one longer than
/ `LONGEST` is cut at its last comma or space.
/ The last word of `sentence` (with its dot) is a short form, not the end of the sentence.
/ Where to cut a long `text`: after its last comma (or else space) within `LONGEST` characters.
/ An answer as it streams in, made into sentences as soon as each is whole: pieces go in with `push`, and `finish`
/ gives what is left at its end. A line is cleaned once it is whole; a sentence that ends within the line still
/ being written is given at once, so the first one is read while the model writes the rest.
/ Where the last sentence of `text` ends (just after its mark), when one does before a space.
/ `---`, `***` or `___` alone on a line.
/ `|---|:--:|` under the head of a table.
/ The line without the marks that begin it (`#`, `>`, `-`, `*`, `+`, `1.`), and whether it should end with a pause.
/ The marks inside a line: emphasis, code, links, pictures, addresses and tags.
/ At `start` (just after `[`): the words up to `]` and, when `(address)` follows, where the link ends.
/ `https://www.example.com/a/b` → `a link to example.com`.
```

### TinyASR

The code that runs the speech models of the same name, by [dkaraush](https://github.com/dkaraush/tinyasr/tree/82df8aaa266baacd80f54f80459028dd24e55b31),
unchanged, under the [Apache License 2.0](THIRD_PARTY_LIBRARIES.md#apache-license-20). Only its build settings differ.

### The start of the AppImage

Only in the AppImage for Linux: its first part is the [runtime of the AppImage project](https://github.com/AppImage/type2-runtime/tree/20251108),
unchanged, under the MIT License (its text is above), Copyright (c) 2004-23 probonopd. It contains [libfuse](https://github.com/libfuse/libfuse) (LGPL-2.1),
[squashfuse](https://github.com/vasi/squashfuse) (BSD-2-Clause), [zstd](https://github.com/facebook/zstd) (BSD-3-Clause),
[zlib](https://zlib.net) (zlib License), [mimalloc](https://github.com/microsoft/mimalloc) (MIT) and [musl](https://musl.libc.org) (MIT). Its source code and how it is built are at the first link.

### Logos

The logos of GitHub, Google, Home Assistant, Notion and Todoist on the Accounts page are from
[Simple Icons](https://simpleicons.org) 15.0.0, which gives them to the public under
[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). These and all other names and logos of products and services
are trademarks of their owners. Jinson shows them only to say which service is meant. Their owners have not approved Jinson and
have no part in it.

## Downloaded by Jinson

These are not in Jinson's packages. Jinson downloads them when you set up what it hears and speaks with, and checks each
against a known SHA-256. It downloads only what your languages need. The two programs run apart from Jinson, as programs of their own.

| What | From | License |
|---|---|---|
| **quickai-voice** 0.7.0, the program that speaks and hears | [everybodyai/quickai-voice](https://github.com/everybodyai/quickai-voice), with its [source code](https://github.com/everybodyai/quickai-voice/tree/v0.7.0) | [GPL-3.0](https://github.com/everybodyai/quickai-voice/blob/v0.7.0/LICENSE). [What is inside](#inside-the-downloaded-programs) |
| **quickai-whisper** 0.2.0, the program that writes down speech | [everybodyai/quickai-whisper](https://github.com/everybodyai/quickai-whisper), from [whisper.cpp](https://github.com/ggml-org/whisper.cpp) | [MIT](https://github.com/everybodyai/quickai-whisper/blob/v0.2.0/LICENSE), both. [What is inside](#inside-the-downloaded-programs) |
| **Kokoro** 1.0, the voices | [hexgrad/Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M), packed by [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) | [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0). The archive also has pronunciation data of [espeak-ng](https://github.com/espeak-ng/espeak-ng) (GPL-3.0 or later) and the dictionary of [jieba](https://github.com/fxsjy/jieba) (MIT). Among the recordings the voices learned from are [Koniwa](https://github.com/koniwa/koniwa) (CC BY 3.0) and [SIWIS](https://datashare.ed.ac.uk/handle/10283/2353) (CC BY 4.0) |
| **Parakeet Ultra**, hears the languages of Europe | [moondream/parakeet-ultra](https://huggingface.co/moondream/parakeet-ultra) by Moondream, trained further from [parakeet-tdt-0.6b-v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) by NVIDIA; [converted to ONNX and made smaller (8 bits)](https://huggingface.co/csukuangfj/sherpa-onnx-nemo-parakeet-tdt-0.6b-ultra-int8) by csukuangfj | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| **TinyASR**, hears about 70 languages | [TelegramMessenger/TinyASR](https://huggingface.co/TelegramMessenger/TinyASR), trained on [YODAS](https://huggingface.co/datasets/espnet/yodas) (CC BY 3.0). The code that runs it is in Jinson: [dkaraush/tinyasr](https://github.com/dkaraush/tinyasr) | [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| **Omnilingual ASR** 300M, tells languages apart, and hears those that the others don't know | [facebookresearch/omnilingual-asr](https://github.com/facebookresearch/omnilingual-asr), © 2025 Meta Platforms, Inc. and affiliates; converted by sherpa-onnx | [Apache-2.0](https://github.com/facebookresearch/omnilingual-asr/blob/main/LICENSE) |
| **Whisper** base, small and large-v3-turbo, hear the other languages | [openai/whisper](https://github.com/openai/whisper), © 2022 OpenAI; [converted for whisper.cpp](https://huggingface.co/ggerganov/whisper.cpp) | [MIT](https://github.com/openai/whisper/blob/main/LICENSE) |
| **The wake word's model**, sherpa-onnx-kws-zipformer-gigaspeech-3.3M | [k2-fsa/sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx/releases/tag/kws-models), by pkufool | Apache-2.0, as its README says |
| **CAM++**, tells voices apart | [modelscope/3D-Speaker](https://github.com/modelscope/3D-Speaker); [converted](https://huggingface.co/csukuangfj/speaker-embedding-models) by csukuangfj | [Apache-2.0](https://github.com/modelscope/3D-Speaker/blob/main/LICENSE) |
| **Silero VAD**, finds speech in sound | [snakers4/silero-vad](https://github.com/snakers4/silero-vad) | [MIT](https://github.com/snakers4/silero-vad/blob/master/LICENSE) |

### Voices for other languages

Jinson's own voice is Kokoro. A voice for another language is downloaded only when you choose it, and only that one. One whose
license limits what you may use it for is neither downloaded nor used before you agree to that license. Those called *mithi-* are one
model, [Mithi v2 Flash](https://huggingface.co/Oomni/mithi-v2-flash) by Oomni, built on Kokoro, Maya2-native and misaki (all
Apache-2.0) and [indic-bert](https://huggingface.co/ai4bharat/indic-bert) (MIT). Most are
[Piper](https://github.com/rhasspy/piper)'s, from [rhasspy/piper-voices](https://huggingface.co/rhasspy/piper-voices), where each
voice's page names its makers and the recordings it learned from; [these are listed below](#what-pipers-voices-learned-from). Those called *-mms* are
[Massively Multilingual Speech](https://huggingface.co/facebook/mms-tts) by Meta,
[converted](https://huggingface.co/willwade/mms-tts-multilingual-models-onnx) by willwade; *arabic-nabra* is
[Nabra](https://huggingface.co/oddadmix/Nabra-82M-v0.1); those called *-cv* are by [Coqui](https://github.com/coqui-ai/TTS), and
*afrikaans-nwu* is of [Mimic 3](https://github.com/MycroftAI/mimic3-voices). Many were packed by
[sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx/releases/tag/tts-models). Piper's and Mithi's voices are read with pronunciation data of
[espeak-ng](https://github.com/espeak-ng/espeak-ng) (GPL-3.0 or later).

| License | Voices |
|---|---|
| [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) | [albanian-edon](https://huggingface.co/rhasspy/piper-voices/tree/main/sq/sq_AL/edon), [bulgarian-dimitar](https://huggingface.co/rhasspy/piper-voices/tree/main/bg/bg_BG/dimitar), [czech-jirka](https://huggingface.co/rhasspy/piper-voices/tree/main/cs/cs_CZ/jirka), [danish-talesyntese](https://huggingface.co/rhasspy/piper-voices/tree/main/da/da_DK/talesyntese), [dutch-alex](https://huggingface.co/rhasspy/piper-voices/tree/main/nl/nl_NL/alex), [dutch-nathalie](https://huggingface.co/rhasspy/piper-voices/tree/main/nl/nl_BE/nathalie), [dutch-pim](https://huggingface.co/rhasspy/piper-voices/tree/main/nl/nl_NL/pim), [dutch-rdh](https://huggingface.co/rhasspy/piper-voices/tree/main/nl/nl_BE/rdh), [dutch-ronnie](https://huggingface.co/rhasspy/piper-voices/tree/main/nl/nl_NL/ronnie), [finnish-harri](https://huggingface.co/rhasspy/piper-voices/tree/main/fi/fi_FI/harri), [french-gilles](https://huggingface.co/rhasspy/piper-voices/tree/main/fr/fr_FR/gilles), [german-kerstin](https://huggingface.co/rhasspy/piper-voices/tree/main/de/de_DE/kerstin), [german-thorsten](https://huggingface.co/rhasspy/piper-voices/tree/main/de/de_DE/thorsten), [greek-rapunzelina](https://huggingface.co/rhasspy/piper-voices/tree/main/el/el_GR/rapunzelina), [hungarian-anna](https://huggingface.co/rhasspy/piper-voices/tree/main/hu/hu_HU/anna), [hungarian-berta](https://huggingface.co/rhasspy/piper-voices/tree/main/hu/hu_HU/berta), [hungarian-imre](https://huggingface.co/rhasspy/piper-voices/tree/main/hu/hu_HU/imre), [italian-paola](https://huggingface.co/rhasspy/piper-voices/tree/main/it/it_IT/paola), [latvian-aivars](https://huggingface.co/rhasspy/piper-voices/tree/main/lv/lv_LV/aivars), [nepali-chitwan](https://huggingface.co/rhasspy/piper-voices/tree/main/ne/ne_NP/chitwan), [norwegian-talesyntese](https://huggingface.co/rhasspy/piper-voices/tree/main/no/no_NO/talesyntese), [persian-amir](https://huggingface.co/rhasspy/piper-voices/tree/main/fa/fa_IR/amir), [persian-ganji](https://huggingface.co/rhasspy/piper-voices/tree/main/fa/fa_IR/ganji), [persian-reza](https://huggingface.co/rhasspy/piper-voices/tree/main/fa/fa_IR/reza_ibrahim), [polish-darkman](https://huggingface.co/rhasspy/piper-voices/tree/main/pl/pl_PL/darkman), [polish-gosia](https://huggingface.co/rhasspy/piper-voices/tree/main/pl/pl_PL/gosia), [polish-mc-speech](https://huggingface.co/rhasspy/piper-voices/tree/main/pl/pl_PL/mc_speech), [portuguese-cadu](https://huggingface.co/rhasspy/piper-voices/tree/main/pt/pt_BR/cadu), [portuguese-faber](https://huggingface.co/rhasspy/piper-voices/tree/main/pt/pt_BR/faber), [portuguese-jeff](https://huggingface.co/rhasspy/piper-voices/tree/main/pt/pt_BR/jeff), [portuguese-tugao](https://huggingface.co/rhasspy/piper-voices/tree/main/pt/pt_PT/tug%C3%A3o), [romanian-mihai](https://huggingface.co/rhasspy/piper-voices/tree/main/ro/ro_RO/mihai), [russian-denis](https://huggingface.co/rhasspy/piper-voices/tree/main/ru/ru_RU/denis), [russian-dmitri](https://huggingface.co/rhasspy/piper-voices/tree/main/ru/ru_RU/dmitri), [slovak-lili](https://huggingface.co/rhasspy/piper-voices/tree/main/sk/sk_SK/lili), [spanish-davefx](https://huggingface.co/rhasspy/piper-voices/tree/main/es/es_ES/davefx), [swedish-nst](https://huggingface.co/rhasspy/piper-voices/tree/main/sv/sv_SE/nst), turkish-fahrettin, turkish-fettah |
| [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/) | [spanish-sharvard](https://huggingface.co/rhasspy/piper-voices/tree/main/es/es_ES/sharvard) |
| [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [basque-antton](https://huggingface.co/rhasspy/piper-voices/tree/main/eu/eu_ES/antton), [basque-maider](https://huggingface.co/rhasspy/piper-voices/tree/main/eu/eu_ES/maider), [czech-kasandra](https://huggingface.co/rhasspy/piper-voices/tree/main/cs/cs_CZ/kasandra), [estonian-news](https://huggingface.co/rhasspy/piper-voices/tree/main/et/et_EE/news), [french-siwis](https://huggingface.co/rhasspy/piper-voices/tree/main/fr/fr_FR/siwis), [icelandic-bui](https://huggingface.co/rhasspy/piper-voices/tree/main/is/is_IS/bui), [icelandic-salka](https://huggingface.co/rhasspy/piper-voices/tree/main/is/is_IS/salka), [icelandic-steinn](https://huggingface.co/rhasspy/piper-voices/tree/main/is/is_IS/steinn), [icelandic-ugla](https://huggingface.co/rhasspy/piper-voices/tree/main/is/is_IS/ugla), [italian-serena](https://huggingface.co/rhasspy/piper-voices/tree/main/it/it_IT/serena), [kazakh-issai](https://huggingface.co/rhasspy/piper-voices/tree/main/kk/kk_KZ/issai), [lithuanian-reginute](https://huggingface.co/rhasspy/piper-voices/tree/main/lt/lt_LT/reginute1), [slovenian-artur](https://huggingface.co/rhasspy/piper-voices/tree/main/sl/sl_SI/artur), [swedish-alma](https://huggingface.co/rhasspy/piper-voices/tree/main/sv/sv_SE/alma), [telugu-venkatesh](https://huggingface.co/rhasspy/piper-voices/tree/main/te/te_IN/venkatesh), [vietnamese-vais1000](https://huggingface.co/rhasspy/piper-voices/tree/main/vi/vi_VN/vais1000), [welsh-bu-tts](https://huggingface.co/rhasspy/piper-voices/tree/main/cy/cy_GB/bu_tts) |
| [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) | [catalan-ona](https://huggingface.co/rhasspy/piper-voices/tree/main/ca/ca_ES/upc_ona), [catalan-pau](https://huggingface.co/rhasspy/piper-voices/tree/main/ca/ca_ES/upc_pau) |
| [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | afrikaans-nwu, [french-upmc](https://huggingface.co/rhasspy/piper-voices/tree/main/fr/fr_FR/upmc), [spanish-daniela](https://huggingface.co/rhasspy/piper-voices/tree/main/es/es_AR/daniela) |
| [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) | arabic-nabra, mithi-bengali, mithi-gujarati, mithi-hindi, mithi-kannada, mithi-malayalam, mithi-marathi, mithi-punjabi, mithi-tamil, mithi-telugu, [spanish-claude](https://huggingface.co/rhasspy/piper-voices/tree/main/es/es_MX/claude), [ukrainian-mykyta](https://huggingface.co/rhasspy/piper-voices/tree/main/uk/uk_UA/mykyta), [ukrainian-tetiana](https://huggingface.co/rhasspy/piper-voices/tree/main/uk/uk_UA/tetiana) |
| [MIT](https://opensource.org/license/mit) | [urdu-aegis](https://huggingface.co/rhasspy/piper-voices/tree/main/ur/ur_PK/aegis_female), [urdu-fasih](https://huggingface.co/rhasspy/piper-voices/tree/main/ur/ur_PK/fasih) |
| [BSD-3-Clause](https://opensource.org/license/bsd-3-clause) | bulgarian-cv, croatian-cv, lithuanian-cv, maltese-cv |
| [AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html) | [french-tom](https://huggingface.co/rhasspy/piper-voices/tree/main/fr/fr_FR/tom) |
| [GPL-2.0](https://www.gnu.org/licenses/old-licenses/gpl-2.0.html) | [armenian-gor](https://huggingface.co/rhasspy/piper-voices/tree/main/hy/hy_AM/gor) |
| [Unlicense](https://unlicense.org) | [spanish-ald](https://huggingface.co/rhasspy/piper-voices/tree/main/es/es_MX/ald) |
| [IndicTTS, IIT Madras](https://www.iitm.ac.in/donlab/indictts/downloads/license.pdf). **For commercial use they ask for an agreement with them** | [hindi-rohan](https://huggingface.co/rhasspy/piper-voices/tree/main/hi/hi_IN/rohan), [malayalam-arjun](https://huggingface.co/rhasspy/piper-voices/tree/main/ml/ml_IN/arjun), [malayalam-meera](https://huggingface.co/rhasspy/piper-voices/tree/main/ml/ml_IN/meera), [telugu-maya](https://huggingface.co/rhasspy/piper-voices/tree/main/te/te_IN/maya) |
| [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). **Not for commercial use** | assamese-mms, azerbaijani-mms, bengali-mms, burmese-mms, faroese-mms, filipino-mms, [greek-joy](https://huggingface.co/rhasspy/piper-voices/tree/main/el/el_GR/joy), gujarati-mms, haitian-mms, hausa-mms, hebrew-mms, indonesian-mms, javanese-mms, kannada-mms, khmer-mms, lao-mms, malagasy-mms, malay-mms, marathi-mms, mongolian-mms, punjabi-mms, shona-mms, somali-mms, sundanese-mms, swahili-mms, tajik-mms, tamil-mms, tatar-mms, thai-mms, turkish-mms, turkmen-mms, uzbek-mms, yoruba-mms |
| [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). **Not for commercial use** | [hindi-pratham](https://huggingface.co/rhasspy/piper-voices/tree/main/hi/hi_IN/pratham), [hindi-priyamvada](https://huggingface.co/rhasspy/piper-voices/tree/main/hi/hi_IN/priyamvada), [korean-kss](https://huggingface.co/rhasspy/piper-voices/tree/main/ko/ko_KR/kss), [luxembourgish-marylux](https://huggingface.co/rhasspy/piper-voices/tree/main/lb/lb_LU/marylux), [russian-ruslan](https://huggingface.co/rhasspy/piper-voices/tree/main/ru/ru_RU/ruslan), [turkish-dfki](https://huggingface.co/rhasspy/piper-voices/tree/main/tr/tr_TR/dfki) |

#### What Piper's voices learned from

As their makers say. Where the license of a voice asks for attribution, this and the voice's page, linked above, give it.

| Voice | Recordings |
|---|---|
| albanian-edon | <https://huggingface.co/edonseki/folsh.ai> |
| armenian-gor | <https://huggingface.co/davit312/piper-TTS-Armenian> |
| basque-antton | <https://huggingface.co/datasets/itzune/antton-dataset> |
| basque-maider | <https://huggingface.co/datasets/itzune/maider-dataset> |
| bulgarian-dimitar | <https://github.com/OHF-Voice/voice-datasets> |
| catalan-ona | <https://collectivat.cat/asr#upc-festcat-tts-corpora> |
| catalan-pau | <https://collectivat.cat/asr#upc-festcat-tts-corpora> |
| czech-jirka | <https://github.com/OHF-Voice/voice-datasets> |
| czech-kasandra | <https://huggingface.co/ondrazarici/Cassandra-Kasandra-piper-cz> |
| danish-talesyntese | <https://www.nb.no/sprakbanken/en/resource-catalogue/oai-nb-no-sbr-21/> |
| dutch-alex | <https://github.com/OHF-Voice/voice-datasets> |
| dutch-nathalie | <https://github.com/OHF-Voice/voice-datasets> |
| dutch-pim | <https://github.com/OHF-Voice/voice-datasets> |
| dutch-rdh | <https://github.com/r-dh/dutch-vl-tts> |
| dutch-ronnie | <https://github.com/OHF-Voice/voice-datasets> |
| estonian-news | <https://metashare.ut.ee/repository/browse/speech-corpus-of-estonian-news-sentences/37b7c5d6a0d411eebb4773db10791bcfb0c0cf788d2d4030bfaf2f2e6e55dd8d/> <https://arxiv.org/abs/2010.02636> |
| finnish-harri | <https://www.kaggle.com/bryanpark/finnish-single-speaker-speech-dataset> |
| french-siwis | <https://datashare.is.ed.ac.uk/handle/10283/2353> |
| french-tom | <https://git.bksp.space/Tjiho/French-tts-model-piper> |
| french-upmc | <https://github.com/marytts/upmc-jessica-data> <https://github.com/marytts/upmc-pierre-data> <http://creativecommons.org/licenses/by-sa/4.0/> |
| german-kerstin | <https://github.com/OHF-Voice/voice-datasets> |
| german-thorsten | <https://github.com/thorstenMueller/Thorsten-Voice> |
| greek-rapunzelina | <https://www.kaggle.com/datasets/bryanpark/greek-single-speaker-speech-dataset> |
| hindi-pratham | <http://creativecommons.org/licenses/by-nc-sa/4.0/> |
| hindi-priyamvada | <http://creativecommons.org/licenses/by-nc-sa/4.0/> |
| hindi-rohan | <https://www.iitm.ac.in/donlab/indictts> <https://www.iitm.ac.in/donlab/indictts/downloads/license.pdf> |
| hungarian-anna | <https://github.com/OHF-Voice/voice-datasets> |
| hungarian-berta | <https://github.com/OHF-Voice/voice-datasets> |
| hungarian-imre | <https://github.com/OHF-Voice/voice-datasets> |
| icelandic-bui | <http://hdl.handle.net/20.500.12537/104> |
| icelandic-salka | <http://hdl.handle.net/20.500.12537/104> |
| icelandic-steinn | <http://hdl.handle.net/20.500.12537/104> |
| icelandic-ugla | <http://hdl.handle.net/20.500.12537/104> |
| italian-paola | <https://github.com/OHF-Voice/voice-datasets> |
| italian-serena | <https://huggingface.co/datasets/committa/serena-synthetic-it-27h> |
| kazakh-issai | <https://github.com/IS2AI/Kazakh_TTS> |
| korean-kss | <https://www.kaggle.com/datasets/bryanpark/korean-single-speaker-speech-dataset> <https://creativecommons.org/licenses/by-nc-sa/4.0/> |
| latvian-aivars | <https://huggingface.co/RaivisDejus/Piper-lv_LV-Aivars-medium> |
| lithuanian-reginute | <https://huggingface.co/datasets/meldynamics/liepa-tts> |
| luxembourgish-marylux | <https://github.com/marytts/marylux-data> <http://creativecommons.org/licenses/by-nc-sa/4.0/> |
| malayalam-arjun | <https://www.kaggle.com/code/mpwolke/indic-tts-malayalam-speech-corpus> |
| malayalam-meera | <https://www.kaggle.com/code/mpwolke/indic-tts-malayalam-speech-corpus> |
| nepali-chitwan | <https://github.com/OHF-Voice/voice-datasets> |
| norwegian-talesyntese | <https://www.nb.no/sprakbanken/en/resource-catalogue/oai-nb-no-sbr-15/> |
| persian-amir | <https://datacula.com/tts-databases> |
| persian-ganji | <https://tts.datacula.com/> |
| persian-reza | <https://huggingface.co/datasets/mah92/Hedayatfar-Persian-Quran-Audio-Dataset> <https://huggingface.co/datasets/mah92/Ibrahim-Walk-English-Quran-Audio-Dataset> |
| polish-darkman | <https://github.com/OHF-Voice/voice-datasets> |
| polish-gosia | <https://github.com/OHF-Voice/voice-datasets> |
| polish-mc-speech | <https://www.kaggle.com/datasets/czyzi0/the-mc-speech-dataset> |
| portuguese-cadu | <https://github.com/OHF-Voice/voice-datasets> |
| portuguese-faber | <https://github.com/OHF-Voice/voice-datasets> |
| portuguese-jeff | <https://github.com/OHF-Voice/voice-datasets> |
| romanian-mihai | <https://github.com/OHF-Voice/voice-datasets> |
| russian-denis | <https://github.com/OHF-Voice/voice-datasets> |
| russian-dmitri | <https://github.com/OHF-Voice/voice-datasets> |
| russian-ruslan | <https://ruslan-corpus.github.io/> <https://creativecommons.org/licenses/by-nc-sa/4.0/> |
| slovak-lili | <https://github.com/OHF-Voice/voice-datasets> |
| slovenian-artur | <https://huggingface.co/datasets/ppisljar/artur_studio_tts/> <https://creativecommons.org/licenses/by/4.0/> |
| spanish-ald | <https://huggingface.co/datasets/rmcpantoja/Ald_Mexican_Spanish_speech_dataset> <http://unlicense.org> |
| spanish-claude | <https://huggingface.co/spaces/HirCoir/Piper-TTS-Spanish> |
| spanish-daniela | <https://www.openslr.org/61/> |
| spanish-davefx | <https://github.com/OHF-Voice/voice-datasets> |
| spanish-sharvard | <https://datashare.ed.ac.uk/handle/10283/574> <http://creativecommons.org/licenses/by/3.0/> <https://www.tandfonline.com/doi/abs/10.3109/14992027.2014.907507> |
| swedish-alma | <https://huggingface.co/yeagersthlm/piper-voice-sv-alma> |
| swedish-nst | <https://www.nb.no/sprakbanken/en/resource-catalogue/oai-nb-no-sbr-17/> |
| telugu-maya | <https://www.iitm.ac.in/donlab/indictts> |
| telugu-venkatesh | <https://huggingface.co/datasets/ai4bharat/indicvoices_r> |
| turkish-dfki | <https://github.com/marytts/dfki-ot-data/> <https://creativecommons.org/licenses/by-nc-sa/4.0/> |
| ukrainian-mykyta | <https://github.com/egorsmkv/ukrainian-tts-datasets> |
| ukrainian-tetiana | <https://github.com/egorsmkv/ukrainian-tts-datasets> |
| urdu-fasih | <https://github.com/OHF-Voice/piper1-gpl> <https://huggingface.co/IhorShevchuk/piper-voice-ur-fasih/resolve/main/samples/sample.wav"></audio>|> <https://huggingface.co/IhorShevchuk/piper-voice-ur-fasih/resolve/main/samples/sample_1.wav"></audio>|> <https://huggingface.co/IhorShevchuk/piper-voice-ur-fasih/resolve/main/samples/sample_2.wav"></audio>|> <https://huggingface.co/IhorShevchuk/piper-voice-ur-fasih/resolve/main/samples/sample_3.wav"></audio>|> <https://huggingface.co/IhorShevchuk/piper-voice-ur-fasih/resolve/main/samples/sample_4.wav"></audio>|> <https://huggingface.co/IhorShevchuk/piper-voice-ur-fasih/resolve/main/samples/sample_5.wav"></audio>|> |
| vietnamese-vais1000 | <https://ieee-dataport.org/documents/vais-1000-vietnamese-speech-synthesis-corpus> <https://creativecommons.org/licenses/by/4.0/> |
| welsh-bu-tts | <https://huggingface.co/datasets/techiaith/bu-tts-cy-en> |

These began as a voice trained on reader 92, Cori Samuel, of [Hi-Fi Multi-Speaker English TTS](https://www.openslr.org/109/) by NVIDIA ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)): basque-maider, catalan-ona, czech-jirka, dutch-nathalie, estonian-news, french-siwis, french-upmc, german-kerstin, greek-rapunzelina, hungarian-anna, hungarian-berta, italian-paola, korean-kss, luxembourgish-marylux, malayalam-meera, polish-gosia, portuguese-faber, russian-dmitri, slovak-lili, spanish-sharvard, telugu-maya, vietnamese-vais1000, welsh-bu-tts.

## Inside the downloaded programs

**quickai-voice 0.7.0** as a whole is under the GPL-3.0, because it contains espeak-ng. Anyone may use it for any purpose, at work
too. Whoever passes it on has to pass on its license and offer its source. It is made from:

| Part | License | Source |
|---|---|---|
| quickai-voice itself | GPL-3.0 | [everybodyai/quickai-voice, v0.7.0](https://github.com/everybodyai/quickai-voice/tree/v0.7.0) |
| espeak-ng, © Jonathan Duddington, Reece H. Dunn and others | GPL-3.0 or later; its Unicode data, Unicode license | [the version used](https://github.com/csukuangfj/espeak-ng/tree/ed530aa113046142eb5115cf2fc9157854d0ffe1) |
| How the voice model Mithi v2 Flash is computed (its folder `mithi`, without weights), made from the program of Oomni | Apache-2.0, in `LICENSE-mithi.txt`, which comes with the program | [Oomni/mithi-v2-flash](https://huggingface.co/Oomni/mithi-v2-flash) |
| sherpa-onnx 1.13.8, with code from Kaldi and k2 | Apache-2.0 | [k2-fsa/sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx/tree/v1.13.8) |
| ONNX Runtime 1.28.2, © Microsoft | MIT; its own parts are in `ThirdPartyNotices-onnxruntime.txt`, which comes with the program | [microsoft/onnxruntime](https://github.com/microsoft/onnxruntime) |
| miniaudio 0.11.25, by David Reid | public domain or MIT-0 | [mackron/miniaudio](https://github.com/mackron/miniaudio) |
| piper-phonemize, © 2023 Michael Hansen, with uni-algo | MIT; uni-algo, public domain or MIT | [the version used](https://github.com/csukuangfj/piper-phonemize/tree/f3ff95afc03640bc1399e113e83361192a2fafb4) |
| OpenFst 1.8.5, © 2005-2026 Google LLC | Apache-2.0 | [csukuangfj/openfst](https://github.com/csukuangfj/openfst/tree/v1.8.5-2026-07-09) |
| kaldifst, kaldi-decoder 0.3.0, kaldi-native-fbank 1.22.3, simple-sentencepiece 0.7 | Apache-2.0 | [kaldifst](https://github.com/k2-fsa/kaldifst), [kaldi-decoder](https://github.com/k2-fsa/kaldi-decoder), [kaldi-native-fbank](https://github.com/csukuangfj/kaldi-native-fbank), [simple-sentencepiece](https://github.com/pkufool/simple-sentencepiece) |
| Eigen 5.0.1 | MPL-2.0, unchanged; some files BSD | [libeigen/eigen, 5.0.1](https://gitlab.com/libeigen/eigen/-/tree/5.0.1) |
| KISS FFT, © 2003-2010 Mark Borgerding | BSD-3-Clause | [mborgerding/kissfft](https://github.com/mborgerding/kissfft) |
| hclust-cpp, © 2011 Daniel Müllner, 2018 Christoph Dalitz | BSD-2-Clause | [csukuangfj/hclust-cpp](https://github.com/csukuangfj/hclust-cpp) |
| JSON for Modern C++ 3.12.0, © 2013-2025 Niels Lohmann | MIT | [nlohmann/json](https://github.com/nlohmann/json) |

**quickai-whisper 0.2.0** is under the MIT License and made from:

| Part | License | Source |
|---|---|---|
| quickai-whisper itself | MIT | [everybodyai/quickai-whisper, v0.2.0](https://github.com/everybodyai/quickai-whisper/tree/v0.2.0) |
| whisper.cpp and ggml, © 2023-2024 The ggml authors | MIT | [the version used](https://github.com/ggml-org/whisper.cpp/tree/2eeeba56e9edd762b4b38467bab96c2517163158) |
| llamafile's matrix code, © 2024 Mozilla Foundation | MIT | in ggml |
| YaRN, © 2023 Jeffrey Quesnelle and Bowen Peng | MIT | in ggml |
| Arm Optimized Routines, © Arm Limited (Apple silicon) | MIT or Apache-2.0 with LLVM exception | in ggml |
| The runtime of mingw-w64 and GCC (Windows), and of GCC (Linux) | their notices are [with the libraries](THIRD_PARTY_LIBRARIES.md#the-runtime-of-the-windows-programs); GCC's with the Runtime Library Exception | [mingw-w64](https://www.mingw-w64.org), [GCC](https://gcc.gnu.org) |

The texts of these licenses that don't come with the programs:

**piper-phonemize (in quickai-voice)**

```
MIT License

Copyright (c) 2023 Michael Hansen

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

**uni-algo (in quickai-voice)**

```
Public Domain License

This is free and unencumbered software released into the public domain.

Anyone is free to copy, modify, publish, use, compile, sell, or distribute this
software, either in source code form or as a compiled binary, for any purpose,
commercial or non-commercial, and by any means.

In jurisdictions that recognize copyright laws, the author or authors of this
software dedicate any and all copyright interest in the software to the public
domain. We make this dedication for the benefit of the public at large and to
the detriment of our heirs and successors. We intend this dedication to be an
overt act of relinquishment in perpetuity of all present and future rights to
this software under copyright law.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN
ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION
WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

MIT License

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

**Unicode data (in espeak-ng, in quickai-voice)**

```
Unicode Data Files include all data files under the directories
http://www.unicode.org/Public/, http://www.unicode.org/reports/,
http://www.unicode.org/cldr/data/, http://source.icu-project.org/repos/icu/, and
http://www.unicode.org/utility/trac/browser/.

Unicode Data Files do not include PDF online code charts under the
directory http://www.unicode.org/Public/.

Software includes any source code published in the Unicode Standard
or under the directories
http://www.unicode.org/Public/, http://www.unicode.org/reports/,
http://www.unicode.org/cldr/data/, http://source.icu-project.org/repos/icu/, and
http://www.unicode.org/utility/trac/browser/.

NOTICE TO USER: Carefully read the following legal agreement.
BY DOWNLOADING, INSTALLING, COPYING OR OTHERWISE USING UNICODE INC.'S
DATA FILES ("DATA FILES"), AND/OR SOFTWARE ("SOFTWARE"),
YOU UNEQUIVOCALLY ACCEPT, AND AGREE TO BE BOUND BY, ALL OF THE
TERMS AND CONDITIONS OF THIS AGREEMENT.
IF YOU DO NOT AGREE, DO NOT DOWNLOAD, INSTALL, COPY, DISTRIBUTE OR USE
THE DATA FILES OR SOFTWARE.

COPYRIGHT AND PERMISSION NOTICE

Copyright © 1991-2018 Unicode, Inc. All rights reserved.
Distributed under the Terms of Use in http://www.unicode.org/copyright.html.

Permission is hereby granted, free of charge, to any person obtaining
a copy of the Unicode data files and any associated documentation
(the "Data Files") or Unicode software and any associated documentation
(the "Software") to deal in the Data Files or Software
without restriction, including without limitation the rights to use,
copy, modify, merge, publish, distribute, and/or sell copies of
the Data Files or Software, and to permit persons to whom the Data Files
or Software are furnished to do so, provided that either
(a) this copyright and permission notice appear with all copies
of the Data Files or Software, or
(b) this copyright and permission notice appear in associated
Documentation.

THE DATA FILES AND SOFTWARE ARE PROVIDED "AS IS", WITHOUT WARRANTY OF
ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE
WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
NONINFRINGEMENT OF THIRD PARTY RIGHTS.
IN NO EVENT SHALL THE COPYRIGHT HOLDER OR HOLDERS INCLUDED IN THIS
NOTICE BE LIABLE FOR ANY CLAIM, OR ANY SPECIAL INDIRECT OR CONSEQUENTIAL
DAMAGES, OR ANY DAMAGES WHATSOEVER RESULTING FROM LOSS OF USE,
DATA OR PROFITS, WHETHER IN AN ACTION OF CONTRACT, NEGLIGENCE OR OTHER
TORTIOUS ACTION, ARISING OUT OF OR IN CONNECTION WITH THE USE OR
PERFORMANCE OF THE DATA FILES OR SOFTWARE.

Except as contained in this notice, the name of a copyright holder
shall not be used in advertising or otherwise to promote the sale,
use or other dealings in these Data Files or Software without prior
written authorization of the copyright holder.
```

**JSON for Modern C++ (in quickai-voice)**

```
MIT License

Copyright (c) 2013-2025 Niels Lohmann

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

**KISS FFT (in quickai-voice)**

```
Copyright (c) 2003-2010 Mark Borgerding . All rights reserved.

Redistribution and use in source and binary forms, with or without modification,
are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice,
this list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice,
this list of conditions and the following disclaimer in the documentation
and/or other materials provided with the distribution.

3. Neither the name of the copyright holder nor the names of its contributors
may be used to endorse or promote products derived from this software without
specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE
ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE
LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER
CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY,
OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE
USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

**hclust-cpp (in quickai-voice)**

```
Copyright:
  * fastcluster_dm.cpp & fastcluster_R_dm.cpp:
     © 2011 Daniel Müllner <http://danifold.net>
  * fastcluster.(h|cpp) & demo.cpp & plotresult.r:
     © 2018 Christoph Dalitz <http://www.hsnr.de/ipattern/>
All rights reserved.

Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:

  * Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.
  * Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

**Intel's code in Eigen (in quickai-voice)**

```
/*
 Copyright (c) 2011, Intel Corporation. All rights reserved.

 Redistribution and use in source and binary forms, with or without modification,
 are permitted provided that the following conditions are met:

 * Redistributions of source code must retain the above copyright notice, this
   list of conditions and the following disclaimer.
 * Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.
 * Neither the name of Intel Corporation nor the names of its contributors may
   be used to endorse or promote products derived from this software without
   specific prior written permission.

 THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
 ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED
 WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
 DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT OWNER OR CONTRIBUTORS BE LIABLE FOR
 ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
 (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES;
 LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON
 ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
 (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS
 SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
*/
```

**jieba's dictionary (in the archive of the Kokoro voices)**

```
The MIT License (MIT)

Copyright (c) 2013 Sun Junyi

Permission is hereby granted, free of charge, to any person obtaining a copy of
this software and associated documentation files (the "Software"), to deal in
the Software without restriction, including without limitation the rights to
use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of
the Software, and to permit persons to whom the Software is furnished to do so,
subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS
FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR
COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER
IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN
CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
```

**llamafile's matrix code (in quickai-whisper)**

```
Copyright 2024 Mozilla Foundation

Permission is hereby granted, free of charge, to any person obtaining
a copy of this software and associated documentation files (the
"Software"), to deal in the Software without restriction, including
without limitation the rights to use, copy, modify, merge, publish,
distribute, sublicense, and/or sell copies of the Software, and to
permit persons to whom the Software is furnished to do so, subject to
the following conditions:

The above copyright notice and this permission notice shall be
included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS
BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN
ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN
CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

**YaRN (in quickai-whisper)**

```
MIT License

Copyright (c) 2023 Jeffrey Quesnelle and Bowen Peng

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

**Arm Optimized Routines (in quickai-whisper for Apple silicon)**

```
Copyright (c) 1999-2022, Arm Limited.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Used if you have them

Jinson can start or talk to programs that you install yourself, such as Claude Code, QuickAI, Ollama, LM Studio, a web browser,
Tesseract, bubblewrap, Python and Node.js, and to the AI services you choose. None of them is part of Jinson or comes with it.
Each has terms of its own, which you accept with whoever makes it. What those say about use at work is in
[Commercial use](https://github.com/everybodyai/jinson/blob/main/COMMERCIAL_USE.md).
