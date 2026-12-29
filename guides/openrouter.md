# OpenRouter

The OpenRouter module adds two speech engines: OpenRouter Fish Audio, and an OpenAI-compatible `/audio/speech` server.

It needs MiraSpeak with engine modules (`voice_engine`). After install, open **Voice engines → OpenRouter**.

## OpenRouter

1. Save an OpenRouter key.
2. Add a voice alias and a Fish voice id.
3. Pick **Fish S3 Pro** or **Fish Drama 3** on the persona or Speak engine chip.

Drama 3 uses the style table on that page. A direction typed on the line, such as `[sleepy, mumbling]`, is kept. S3 Pro speaks plain text.

A Python change in MiraSpeak needs a service restart. The module page itself hot-reloads with the other pages.

## OpenAI-compatible

Open **Voice engines → OpenAI speech**. Use an `https` base URL, or `http` to localhost. The key is optional.

## Install

Install from URL with the MiraSpeak-modules tree link for `openrouter` after that folder is tagged. The module asks for voice engine, network, and speak.
