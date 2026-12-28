# Third-party licenses

Jinson contains, downloads or works with the things below, which others made. Each keeps its own license, and each license
applies only to what it covers. This list is for Jinson 0.3.1 on Linux, Windows and macOS.

**For use at work:** nothing in this list forbids commercial use or needs a license you have to pay for. Attribution is what these
licenses ask for, and this list gives it. If you pass Jinson's downloads on to others, their terms for that apply to you: for
quickai-voice, the GPL. The AI you connect is another matter: see
[Commercial use](https://github.com/everybodyai/jinson/blob/main/COMMERCIAL_USE.md).

- [In Jinson](#in-jinson): the font, the logos, code from QuickAI
- [Downloaded by Jinson](#downloaded-by-jinson): the programs and models it hears and speaks with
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
against a known SHA-256. The two programs run apart from Jinson, as programs of their own.

| What | From | License |
|---|---|---|
| **quickai-voice** 0.6.0, the program that speaks and hears | [everybodyai/quickai-voice](https://github.com/everybodyai/quickai-voice), with its [source code](https://github.com/everybodyai/quickai-voice/tree/v0.6.0) | [GPL-3.0](https://github.com/everybodyai/quickai-voice/blob/v0.6.0/LICENSE). [What is inside](#inside-the-downloaded-programs) |
| **quickai-whisper** 0.2.0, the program that writes down speech | [everybodyai/quickai-whisper](https://github.com/everybodyai/quickai-whisper), from [whisper.cpp](https://github.com/ggml-org/whisper.cpp) | [MIT](https://github.com/everybodyai/quickai-whisper/blob/v0.2.0/LICENSE), both. [What is inside](#inside-the-downloaded-programs) |
| **Kokoro** 1.0, the voices | [hexgrad/Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M), packed by [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) | [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0). The archive also has pronunciation data of [espeak-ng](https://github.com/espeak-ng/espeak-ng) (GPL-3.0 or later) and the dictionary of [jieba](https://github.com/fxsjy/jieba) (MIT). Among the recordings the voices learned from are [Koniwa](https://github.com/koniwa/koniwa) (CC BY 3.0) and [SIWIS](https://datashare.ed.ac.uk/handle/10283/2353) (CC BY 4.0) |
| **Parakeet Ultra**, hears the languages of Europe | [moondream/parakeet-ultra](https://huggingface.co/moondream/parakeet-ultra) by Moondream, trained further from [parakeet-tdt-0.6b-v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) by NVIDIA; [converted to ONNX and made smaller (8 bits)](https://huggingface.co/csukuangfj/sherpa-onnx-nemo-parakeet-tdt-0.6b-ultra-int8) by csukuangfj | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| **Omnilingual ASR** 300M, hears Arabic, the languages of India and more | [facebookresearch/omnilingual-asr](https://github.com/facebookresearch/omnilingual-asr), © 2025 Meta Platforms, Inc. and affiliates; converted by sherpa-onnx | [Apache-2.0](https://github.com/facebookresearch/omnilingual-asr/blob/main/LICENSE) |
| **Whisper** base, small and large-v3-turbo, hear the other languages | [openai/whisper](https://github.com/openai/whisper), © 2022 OpenAI; [converted for whisper.cpp](https://huggingface.co/ggerganov/whisper.cpp) | [MIT](https://github.com/openai/whisper/blob/main/LICENSE) |
| **The wake word's model**, sherpa-onnx-kws-zipformer-gigaspeech-3.3M | [k2-fsa/sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx/releases/tag/kws-models), by pkufool | Apache-2.0, as its README says |
| **CAM++**, tells voices apart | [modelscope/3D-Speaker](https://github.com/modelscope/3D-Speaker); [converted](https://huggingface.co/csukuangfj/speaker-embedding-models) by csukuangfj | [Apache-2.0](https://github.com/modelscope/3D-Speaker/blob/main/LICENSE) |
| **Silero VAD**, finds speech in sound | [snakers4/silero-vad](https://github.com/snakers4/silero-vad) | [MIT](https://github.com/snakers4/silero-vad/blob/master/LICENSE) |

## Inside the downloaded programs

**quickai-voice 0.6.0** as a whole is under the GPL-3.0, because it contains espeak-ng. Anyone may use it for any purpose, at work
too. Whoever passes it on has to pass on its license and offer its source. It is made from:

| Part | License | Source |
|---|---|---|
| quickai-voice itself | GPL-3.0 | [everybodyai/quickai-voice, v0.6.0](https://github.com/everybodyai/quickai-voice/tree/v0.6.0) |
| espeak-ng, © Jonathan Duddington, Reece H. Dunn and others | GPL-3.0 or later; its Unicode data, Unicode license | [the version used](https://github.com/csukuangfj/espeak-ng/tree/ed530aa113046142eb5115cf2fc9157854d0ffe1) |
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
