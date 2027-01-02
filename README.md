<p align="center">
  <img src="assets/jinson.svg" width="96" height="96" alt="">
</p>

<h1 align="center">Jinson</h1>

<p align="center">
  <strong>Talk to your computer. Decide how far it goes.</strong>
</p>

<p align="center">
  <a href="https://jinson.everybodyai.dev">Website</a> ·
  <a href="https://github.com/everybodyai/jinson/releases">Releases</a> ·
  <a href="https://github.com/everybodyai/jinson/issues">Issues</a> ·
  <a href="DISCLAIMER.md">Disclaimer</a>
</p>

Jinson is an assistant for your desktop. You talk with the AI you choose, by voice or by typing, and it uses your screen,
mouse, files and apps only as far as you allow.

> [!CAUTION]
> **Jinson can do harm, and you use it entirely at your own risk.** It lets an AI act on your computer: click, type, run
> commands, change and delete files, and write in your name. AIs get things wrong, and what they do may be impossible to undo.
> Jinson comes without warranty of any kind, and as far as the law allows, its makers are not liable for any damage. Read the
> [full disclaimer](DISCLAIMER.md) before you download it. If you do not agree, do not use Jinson.

> [!NOTE]
> **The alpha 0.3.4 is out:** [download it](https://github.com/everybodyai/jinson/releases/tag/v0.3.4) for Linux, Windows or
> macOS. Or install it with [Homebrew](https://github.com/everybodyai/homebrew-jinson) on Linux:
> `brew install everybodyai/jinson/jinson`, or with [Scoop](https://github.com/everybodyai/scoop-jinson) on Windows. To get a
> message about new versions, choose **Watch › Custom › Releases** at the top of this page.

> [!WARNING]
> **The Windows and macOS versions are partially tested.** They may not start, may not work as described here, and their
> permissions and stop keys may fail.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/window-dark.png">
    <img src="assets/window-light.png" width="760" alt="Jinson's page What it may do: a choice of Only talk, Talk and look, and Talk, look and act, then a switch each for seeing shared screens, reading open windows and reading what you copied.">
  </picture>
</p>

## What this repository is for

It has Jinson's releases and its issues. The source code is not here; see [Terms](#terms).

- **Something doesn't work, or you have an idea:** [open an issue](https://github.com/everybodyai/jinson/issues/new/choose).
  Issues are public, so leave out names, keys and anything private.
- **A security problem:** please [report it privately](https://github.com/everybodyai/jinson/security/advisories/new).

## What it needs

| System | | Tested |
| --- | --- | --- |
| Linux | Ubuntu 24.04 or newer, or another Linux as new (glibc 2.39), on an Intel or AMD processor | On Ubuntu, with GNOME |
| Windows | 64-bit Windows 10 (1809) or newer, on an Intel or AMD processor | Partially tested |
| macOS | macOS 12.3 or newer, on Apple silicon (M1 or later) or an Intel processor | Partially tested |

On the first start, Jinson downloads about 460 MB to hear and speak with.

You also need an AI to talk to: Claude, OpenAI, Gemini, xAI, Mistral, DeepSeek, Groq or OpenRouter with your own sign-in or
key, or one on your own computer with QuickAI, Ollama or LM Studio. Claude through Claude Code can see your screen, use the mouse
and keyboard, and work in files, as far as you allow. Another AI only talks and looks things up, until you let it use Jinson's
tools too; not every AI can.

## Privacy

Jinson has no account with us and is made to send us nothing. What you say, as text, and what you let it see go to the AI you
choose. With Claude Code, that includes what is connected to your Claude account, unless you switch it off. Sound is turned into text on your own computer. A
recorder, off until you start it, keeps everything the microphone hears there. More in [Privacy](PRIVACY.md).

## Terms

- **Free to use.** Jinson is free for personal and commercial use. An AI service you choose may charge you for its use.
- **Commercial use.** Nothing in Jinson, and nothing it needs to hear and speak, needs a paid license. Some voices for other languages,
  which you can choose besides, limit commercial use. The AI you connect may need a business plan or a license of its own: for
  Claude, a Team, Enterprise or Console (API) account.
  [Which services and models, and what they need](COMMERCIAL_USE.md)
- **What it is made from.** [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md) names the work of others in Jinson and in what it
  downloads, with their licenses.
- **Source code.** It is not published. Whether it will be released is still to be decided.
- **At your own risk.** The [disclaimer](DISCLAIMER.md) applies.
