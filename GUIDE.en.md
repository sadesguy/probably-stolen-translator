# Probably Stolen Mod Translator

[Русский](README.md) · **English** · [0.6.3 preview](https://github.com/sadesguy/probably-stolen-translator/releases/tag/v0.6.3)

**Enable the translator and leave Language on Auto** to follow the game. Translations from mod authors, the included tables and your saved translations all work offline. You won’t need to install any extra software.

> **[Mac with helper](https://github.com/sadesguy/probably-stolen-translator/releases/download/v0.6.3/Probably-Stolen-0.6.3-Mac.zip)** · **[Windows x64 with helper](https://github.com/sadesguy/probably-stolen-translator/releases/download/v0.6.3/Probably-Stolen-0.6.3-Windows.zip)**
>
> [Mod only (Workshop-Mod.zip)](https://github.com/sadesguy/probably-stolen-translator/releases/download/v0.6.3/Workshop-Mod.zip) · [SHA-256 checksums](https://github.com/sadesguy/probably-stolen-translator/releases/download/v0.6.3/SHA256SUMS.txt)
>
> Download one ZIP. Each contains the same mod. Choose the Mac bundle for offline Russian drafts on Apple silicon. Both bundles include the optional ChatGPT helper.

**[Offline drafts, ChatGPT and manual translation](ADVANCED.en.md)**

**0.6.3 fixes activation on game 1.0.2.2 (102 Rev2) with scanner 6.** If you have 0.6.2, download the mod only and keep your helper. Replace `LocalModTranslator` and confirm the update if prompted. It requests no extra permissions.

In **Mods**, search by translated name, original name or mod ID. Translated cards and search work without patching the mod loader. When the game is in Russian and the translator is set to **Auto** or **Русский**, the translator fills 15 missing Russian translations in the base game’s in-memory tables.

## Translation options

- **Offline Russian drafts on Apple silicon Macs** — In **Mods → Mod Translator → Settings**, select **Русский** and click **Apply**. Run `Start Offline.command` and click **Offline draft translation (Mac)** or **«Черновой перевод без интернета (Mac)»**. The included language packs translate English and Simplified Chinese. No account, extra download or local LLM is needed. Drafts stay separate on your Mac. Check dialogue for context and gender.
- **ChatGPT** — Open **Mods → Mod Translator → Settings → Subscription setup and copy instructions**. Run **Start Translator** for Standard. **Start Fast** allows up to 18 parallel requests on Mac or 6 on Windows. Both use GPT-6.3 Astra with Low reasoning. Click **Translate all mods with ChatGPT** to share eligible lines. For other chats, open manual translation. The first available lines appear automatically.
- **Workshop updates** — The translator can reuse unchanged text from the same mod. New author translations take priority. **Mods** shows gaps or drafts. **Settings** shows counts by mod and version warnings. Only eligible parts of titles, descriptions and table entries count.

[Using the old Russian translator? Go to the 0.4.x helper instructions.](#helper)

## Install or update

1. Close the game. In your Steam library, right-click **Probably Stolen → Manage → Browse local files**.
2. If you already have a `LocalModTranslator` folder, move it out of `Mods` and keep it as a backup. **Leave your saves and the `ModData` folder in place.** Your saved translations live in `ModData`.
3. Extract the ZIP outside Steam. Copy only `LocalModTranslator` into `Mods`. Create `Mods` if needed. Check for `Mods/LocalModTranslator/manifest.xml`. Keep the entire `Subscription Helper` folder outside Steam if you downloaded a bundle.
4. Start the game, open **Mods**, enable the mods you want translated and select **Mod Translator**. Review the network permission for MyMemory and personal API requests, enable the translator and restart the game. **Online translation is off by default.**
5. Open **Mods → Mod Translator → Settings**. Keep **Translate mods** checked. Under **Language**, leave **Auto** selected or choose one of 28 languages, then click **Apply**. Check the language in the status line. If you still see old text, reopen the menu or conversation.

If the game warns that **Item Details** is missing, you can continue. That mod is only used for hover history. [How the game handles mod dependencies](https://github.com/dragonpan2/probably-stolen-modding/blob/main/ModdingGuide.md#depending-on-another-mod)

## If some lines are missing

Open **Mods → Mod Translator → Settings** to check for gaps after a Workshop update. New or changed text may need translation. Use the [offline or ChatGPT helper](ADVANCED.en.md) or one of the in-game methods below. Only share text you have permission to send.

### Translate automatically with MyMemory

1. Read the notice in the translator’s settings. If you agree, check **Translate online with MyMemory** and click **Apply**. Approving network access during installation alone doesn’t start translation requests.
2. Play as usual. When the game requests an eligible line with no translation, the mod sends it to MyMemory automatically. Check the queue and **Saved this session** in settings.
3. Your choice persists across restarts. To stop requests and clear the queue, uncheck the box and click **Apply**. Saved translations stay on your device. You can’t recall data already sent.

**What goes to MyMemory.** The mod sends the original line template and language pair over HTTPS. It excludes values the game inserts into placeholders such as `{0}`, local mods, saves and dialogue history.

**How the service handles data.** [MyMemory’s terms](https://mymemory.translated.net/terms-and-conditions) say it stores submitted text long term and may log your IP address. It may share data with external contractors, including machine translation providers. The terms don’t name them.

**Limits.** MyMemory allows [5,000 characters a day for anonymous use](https://mymemory.translated.net/doc/usagelimits.php) and [up to 500 UTF-8 bytes per source line](https://mymemory.translated.net/doc/spec.php). Existing translations still work if you go offline or reach the limit.

### Translate manually with ChatGPT, Claude or Gemini

Use your usual chat, including a subscription you already have. Sign in through your own browser or app. The mod can’t sign in to your account, read your conversation or send chat messages. The service’s data policies apply when you send the text yourself. This option needs no API key.

1. For manual sharing only, stop any active API session and turn off MyMemory. Choose a language, click **Apply**, then **Manually via ChatGPT, Claude or Gemini**.
2. Leave **All enabled Workshop mods** selected or choose one mod. Wait for up to eight missing lines to appear automatically. If the field stays empty, check the target language and enabled mods. The translator skips text it already covers.
3. Review the top field. Click inside it and press **Ctrl+A**, then **Ctrl+C**. Paste the prompt into your chat and send it. Leave the game’s translation window open until you’ve saved the reply.
4. Copy the full JSON reply. Scroll down in the translation window if needed, click the lower field and press **Ctrl+V**. Click **Check and save**. The next batch appears automatically.
5. If the game rejects the reply, ask the chat for one JSON object with all the original keys, no commentary and unchanged placeholders such as `{0}`. Repeat step 4. If you’ve switched mods, languages or batches, prepare a fresh prompt.

### Optional automatic translation with a personal API key

**API billing is separate from your chat subscription.** Check your provider’s pricing and model access before starting. Each start permits up to **20 requests**. The cost depends on your plan. Starting again allows another 20 requests.

> **Other mods in the same game process may read your key from memory.** Only use this option if you trust every loaded mod. The translator keeps the key out of settings and the translation cache. Enter it only in the **Personal API key** field. Never paste it into a chat or bug report.

API keys must be 24 to 512 characters long. Check the prefix against your provider.

| Provider | Model | Key starts with |
|---|---|---|
| [OpenAI](https://developers.openai.com/api/docs/models/gpt-6-luna) (ChatGPT) | `gpt-6-luna` | `sk-proj-` |
| [Anthropic](https://platform.claude.com/docs/en/models/haiku-5-5/overview) (Claude) | `claude-haiku-5-5` | `sk-ant-api` |
| [Google](https://aistudio.google.com/docs/models/gemini-3.5-flash-lite) (Gemini) | `gemini-3.5-flash-lite` | `AIza` or `AQ.` |

1. Enable **Translate mods**, turn off MyMemory, choose your language and click **Apply**. Click **Use my API key (separate billing)**.
2. Choose your provider and paste its API key into the masked field.
3. Check the target language and terms. If you agree to share text and accept possible charges, check the box and click **Start API translation**. As you play, the selected provider receives one original line per HTTPS request with the language pair and translation instructions. Its data retention policies apply.
4. Watch the request counter in settings. To stop early, click **Stop API and forget key**. Closing settings alone leaves the session running. The session ends at the limit, on error, when you change languages or apply settings changes, or when you quit. Restarting requires your key and consent again.

If the Start button stays dim, check that you have selected the provider and ticked the consent box. Switching providers clears the key and the checkbox. If a session stops before 20 requests, check the key, model access, API balance and connection. The translator won’t switch to a different service on its own.

## What stays available offline?

- The translator saves accepted results in `ModData/local_mod_translator`, separate from Workshop files. After updates it can reuse unchanged text. New translations from mod authors take priority.
- The mod includes **4,970 entries across 11 languages** and offers **28 target languages**. Coverage depends on the mod and language. Images, custom interfaces, long lines, complex formatting and unsupported language pairs can leave text unchanged. Format checks can’t guarantee an accurate translation.
- In-game testing covered the Russian menu, translated search and mod descriptions. Paid API tests used simulated replies. Full playthroughs and every language combination remain untested.

The optional helpers include the [Go runtime](notices/Go-LICENSE.txt). The Mac bundle includes offline translation licenses and engine source in `Subscription Helper`.

The Thai fallback uses glyphs derived from [Noto Sans Thai](https://github.com/notofonts/thai) 2.002. Copyright 2022 The Noto Project Authors. The ZIP includes the [SIL Open Font License 1.1](https://scripts.sil.org/OFL) in `OFL.txt`.

---

## Older Russian translator · 0.4.x only

The following steps and screenshots are for the [0.4.12.3 release](https://github.com/sadesguy/probably-stolen-translator/releases/tag/v0.4.12.3). Skip this section for 0.6.3. Keep just one translator in `Mods` at a time.

## 1. Install the game mod

1. Close *Probably Stolen*. In Steam, open the game's **Manage → Browse local files**.
2. Download [Workshop-Mod.zip](https://github.com/sadesguy/probably-stolen-translator/releases/download/v0.4.12.3/Workshop-Mod.zip). Despite the filename, this is the **manual installation**. Create a folder named `LocalModTranslator` inside the game's `Mods` folder. Put the two extracted files in it:
   ```text
   Mods/LocalModTranslator/
   ├── manifest.xml
   └── LocalModTranslator.dll
   ```
3. Start the game. In **Mods** (`Моды`), select **Локальный переводчик модов** and activate it. The mod asks for network access to reach your local helper and permission to open this guide in your browser. If upgrading from [0.4.11](https://github.com/sadesguy/probably-stolen-translator/releases/tag/v0.4.11), select **Review and enable** to approve the new browser-link permission. Enable the mods you want translated, restart the game and select **Русский** as the game language. [How the game handles permissions and updates.](https://github.com/dragonpan2/probably-stolen-modding/blob/main/ModdingGuide.md#what-players-see)
4. In the main menu, open the translator's **settings**. If a matching offline pack is already installed, load your save and play. Otherwise click **Перевести все моды** (“Translate all mods”). If the helper isn't running, click **Открыть инструкцию на GitHub** (“Open the guide on GitHub”). If no browser appears, open `https://sadesguy.github.io/probably-stolen-translator/en.html#helper` in your browser. **Leave the settings window open.**

<a id="helper" name="helper"></a>

**For 0.4.x only.** [Back to the 0.6.3 guide](https://sadesguy.github.io/probably-stolen-translator/en.html).

## 2. Start the local AI helper

Download **one** file for your computer. Extract the **entire** archive to your own folder **outside Steam**. Do not put the helper in `Mods` or run it from the ZIP preview. The [game's scanner rules](https://github.com/dragonpan2/probably-stolen-modding/blob/main/ModdingGuide.md#capabilities-and-the-scanner) are why the launcher is separate.

| Computer | Get this ZIP | Double-click after extraction |
| --- | --- | --- |
| Windows 10/11 x64, Intel or AMD | [Windows-Local-AI.zip](https://github.com/sadesguy/probably-stolen-translator/releases/download/v0.4.12.3/Windows-Local-AI.zip) | `helper/Start Translator.cmd` |
| Apple Silicon Mac running the Steam game through Wine | [Mac-Local-AI.zip](https://github.com/sadesguy/probably-stolen-translator/releases/download/v0.4.12.3/Mac-Local-AI.zip) | `companion/Start Translator.command` in **Finder**, not Wine |

![Illustration: extract your platform ZIP outside Steam, then open Start Translator.cmd inside helper on Windows or Start Translator.command inside companion on Mac.](assets/start-helper.png)

- **Windows:** Use a local NTFS drive. The helper includes Python. It needs a physical Vulkan-capable GPU, its driver, and the [Microsoft Visual C++ v14 x64 runtime](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist).
- **Mac:** The helper uses Metal and needs native ARM64 Python 3.9 or newer. If missing, use the [Python.org macOS installer](https://www.python.org/downloads/macos/). Intel Macs and Rosetta Python are not supported.
- **First run:** Allow about **6 GB of free disk space**, plus enough GPU memory for the model. The helper asks before downloading about **5.2 GB**: [Google's Gemma model](https://huggingface.co/google/gemma-4-E4B-it-qat-q4_0-gguf) and the [llama.cpp engine](https://github.com/ggml-org/llama.cpp/releases/tag/b12477). No need to install them manually. Your dialogue is processed locally, never sent to a cloud translator. To check your ZIP, compare its SHA-256 against the [release checksums](https://github.com/sadesguy/probably-stolen-translator/releases/download/v0.4.12.3/SHA256SUMS.txt).

**Saw `download_size_or_sha256_mismatch`, `HTTPError` or `untrusted_download_redirect` in an older Mac helper?** Download the new [Mac-Local-AI.zip](https://github.com/sadesguy/probably-stolen-translator/releases/download/v0.4.12.3/Mac-Local-AI.zip) and extract it to a separate folder. With the game open, double-click `companion/Start Translator.command` **from the new folder**. If the existing llama.cpp engine passes verification, the helper asks to download only the model.

Version 0.4.12.2 discarded incomplete downloads, so progress lost in that version cannot be recovered. The new helper keeps a private `.part` file. If the connection drops, leave the window open while it reconnects. If the helper stops, run it again with the game open to resume from the saved bytes. It won't load the model until the full file's size and SHA-256 match.

If the helper shows an HTTP retry delay, wait. If it stops on an HTTP error, report just the status and server name (for example, `HTTP 429` and `huggingface.co`), not the full URL.

### If your Mac says “Start Translator.command” Not Opened

If Apple says it **could not verify** the file, click **Done**. The launcher is unsigned and has not been notarized by Apple. If macOS instead says the file **contains malware**, is damaged or will damage your computer, **do not run it**.

If you downloaded the ZIP from this release, open Terminal and run `shasum -a 256 ~/Downloads/Mac-Local-AI.zip`. Compare the result with the `Mac-Local-AI.zip` line in the [0.4.12.3 checksums](https://github.com/sadesguy/probably-stolen-translator/releases/download/v0.4.12.3/SHA256SUMS.txt). Stop if they differ.

Only if you trust the source and the checksum matches: go to **System Settings → Privacy & Security**, find the warning for `Start Translator.command`, click **Open Anyway**, then **Open**. This makes an exception for that file only; don't disable Gatekeeper. [Apple’s walkthrough with screenshots](https://support.apple.com/en-us/102445).

## 3. Prepare, then play offline

1. Keep the helper window open. Wait for **Ready** on Windows, or **GPU MTL0: … model layers offloaded** on Mac.
2. Return to the mod settings. Click **Проверить и продолжить** (“Check and continue”) if the instructions are showing; otherwise click **Перевести все моды**. This scans installed mods for missing or suspect translations. **Проверить все диалоги** (“Review all dialogue”) is optional and slower.
3. Keep the settings open until **Офлайн-пакет готов** (“Offline pack ready”) appears. This confirms the game saved the pack. Now load your save. After adding or updating mods, repeat preparation to refresh it.

![Illustration: select Перевести все моды, start the helper if asked, select Проверить и продолжить and wait for Офлайн-пакет готов before loading a save.](assets/prepare-offline.png)

Quitting the game stops the helper and unloads the model from memory. Model files stay on disk for next time. If you quit during preparation, reopen the game, start the helper again and repeat step 3. Completed rows in the helper cache are reused.

### If something doesn't work

- **The mod is missing:** Check the two-file layout above. An extra enclosing folder, an unextracted ZIP or the helper in place of the mod won't work. Restart after activation.
- **The game can't find the helper:** Open the game first, then use the exact launcher for your platform. Wait for the ready message, then click **Проверить и продолжить**. Do not disable SmartScreen or Gatekeeper to run a blocked download.
- **GPU check failed:** Check the GPU driver and available GPU memory; Windows also needs the x64 runtime above. No CPU or cloud fallback is used.
- **A line stays untranslated:** The mod reads supported localization tables, not lettering baked into images or every custom interface. It may skip text it can't translate reliably. For dialogue, try the optional full review.
- **“0 строк для офлайн-перевода” instead of “ready”:** No rows were saved to the new pack. Existing Russian text still works. Check that the mods you expected to translate have finished downloading and contain supported text tables.
