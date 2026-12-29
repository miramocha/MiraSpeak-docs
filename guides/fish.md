# Fish Audio

Fish Audio is a cloud voice engine. The official **Fish Audio** module adds it. You pick the service: Fish Audio's own API (the default), OpenRouter, or another compatible server.

- It needs MiraSpeak with engine modules (module API 1 with the `voice_engine` permission). An older MiraSpeak refuses the install with "Unknown permission: voice_engine."
- MiraSpeak keeps each service's key in your OS credential store (keyring), never in `settings.toml`.
- The engine id is `fish`. The page is **Voice engines → Fish Audio**.

## Install

On **Integrations → Modules**, select **Install from URL…** and paste the MiraSpeak-modules tree link for the `fish` folder. Official module URLs are in [Modules](../architecture/modules.md#official-modules).

The consent screen lists what the module asks for: **voice engine**, **network**, and **speak**. A Python module runs inside MiraSpeak with the same access as the app.

The page has five tabs: Connection, Voices, Directions, Usage, and Playback.

## Connection

Pick the service, save its API key, and pick the model. Each service keeps its own key. Voices, directions, and the usage meter are shared. The same Fish voice id works on Fish Audio and OpenRouter.

| Service | Key | Notes |
| --- | --- | --- |
| Fish Audio | From your Fish Audio account | Fish Audio's own API. Needs API credit. Credits of the fish.audio app don't count. Offers Fish S3 Pro, Fish Drama 3, and Fish S3 Pro (free). Has a latency setting. |
| OpenRouter | From your OpenRouter account | Offers Fish S3 Pro and Fish Drama 3, or any other model id. Can write the cost of each request to the log. |
| Other server | Optional for a server on this PC | Any OpenAI-compatible `/audio/speech` host. Use `https`, or `http` to localhost. Offers Fish S3 Pro and Fish Drama 3, or any other model id. |

A new install uses Fish Drama 3. When you change service, the module keeps the current model if that service offers it. Otherwise it picks Fish Drama 3 or Fish S3 Pro.

Fish Audio serves an unknown model id as S3 Pro and bills it, so that service takes only the listed models. OpenRouter and Other server take any model id.

**Advanced** on Connection holds **Audio format** and the request options for the picked service.

| Setting | Values |
| --- | --- |
| Audio format | PCM (starts sooner), or MP3 (waits for the whole line). Default PCM. |
| Latency | Fish Audio only. Best quality, Balanced, or Starts soonest. Default Balanced. |
| Write the cost of each request to the log | OpenRouter only. Off by default. |

## Voices

A new install starts with seven voices: Sultry Confidante, Cute anime girl, Anime, Anime Girl Voice, Confident Baddie, Sarcastic Goth Girl, and Confident AI Friend. Remove the ones you don't want. A saved voice list is never changed.

Add a name and a Fish voice id. **Test** speaks a line as that voice. **Edit** changes the voice id. The name stays as it is, because personas and presets find the voice by it.

Until a key is saved (except a server on this PC) or a voice is added, the engine list shows the warning and the reason.

## Directions

Fish S3 Pro and Fish Drama 3 act out bracketed directions. A model id that contains `drama` or `s3-pro` takes directions. Any other id speaks plain text, and the module strips the brackets.

| Model | Directions |
| --- | --- |
| Fish S3 Pro | A `[direction]` prefix from the style table, a persona override, or directions typed on the line. |
| Fish S3 Pro (free) | Fish Audio only. S3 Pro at no cost under fair-use limits, at normal pace. The usage meter doesn't count it. |
| Fish Drama 3 | The same as S3 Pro. |

The Style chip lists Normal, then each style in the table. A new install starts with Happy, Sad, Angry, Excited, Whispering, Sympathetic, Amused, and Teasing.

Open a style on Directions to change how everyone, or one persona, acts it. A persona with an empty field uses everyone's direction. A direction can't contain `[` or `]`.

**Base direction** joins every line, for everyone or one persona. With base `soft, warm` and a `[teasing]` line, Fish gets `[soft, warm, teasing]`. Keep it to a few words, since each line is billed with it.

Directions are free-form. Write `[teasing, trying not to laugh]` at the start of a sentence, or a sound such as `[small laugh]` where it happens. A sound at the start keeps the chosen style. A catalog `[id]` on the line is rewritten to that style's direction. `[normal]` is dropped.

Pick Fish S3 Pro or Fish Drama 3 on the persona or Speak engine chip.

## Usage

The Usage tab counts the UTF-8 bytes sent to Fish, directions included. The free model and a server on this PC count as 0. The meter can stop at a limit.

## Playback

MiraSpeak adds **Speech cache** and **Generate ahead**, the same as its other engines. PCM streams at 44.1 kHz unless the response names another rate. MP3 is decoded as a whole clip.

## Errors

| Status | What the line says |
| --- | --- |
| 401 | key was rejected |
| 402 | insufficient credits. On Fish Audio: no Fish Audio API credit left, or the key reached its spend limit |
| 429 | rate limited, try again |
| 400 | On Fish Audio, when the voice id is unknown: Fish Audio has no voice with that id |

If a 401, 402, or 429 error is unhandled, the line falls back to the default engine.

Until the module is installed and enabled, a line that uses Fish Audio speaks with Kokoro's first voice instead. The line's row says why. Settings don't change, so the line uses Fish Audio again once the module runs.

## License

The module code is MIT.
