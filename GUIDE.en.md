# Probably Stolen Mod Translator

[Русский](README.md) · **English** · [0.5.0 preview](https://github.com/sadesguy/probably-stolen-translator/releases/tag/v0.5.0-preview)

**Enable the translator and leave Language on Auto** to follow the game. You can also pick one of 28 languages. Play offline with translations from mod authors, the included tables and your saved packs. No helper, model, account or API key is required.

> **[Download Workshop-Mod.zip](https://github.com/sadesguy/probably-stolen-translator/releases/download/v0.5.0-preview/Workshop-Mod.zip)** · [SHA-256 checksum](https://github.com/sadesguy/probably-stolen-translator/releases/download/v0.5.0-preview/SHA256SUMS.txt)
>
> This preview is a manual GitHub download. It has passed local tests and an offline scan. In-game testing is still pending. There is no Steam Workshop release yet.

[Using the old Russian translator? Go to the 0.4.x helper instructions.](#helper)

## Install or update

1. Close the game. In your Steam library, open **Probably Stolen → Manage → Browse local files**.
2. If you have an older `LocalModTranslator` folder, move it out of `Mods` and keep it as a backup. Leave your saves and `ModData` alone.
3. Extract the **one folder** from the ZIP into `Mods`. Check for `Mods/LocalModTranslator/manifest.xml`, with `LocalModTranslator.dll` and `Localization` alongside it.
4. Open **Mods**, enable the mods you want translated and select **Mod Translator**. Review the network permission, enable the translator and restart the game. Once enabled, the name may appear as **Translate mods**. An **Item Details** warning only concerns optional hover history. You can play without it. [Game developer’s guide](https://github.com/dragonpan2/probably-stolen-modding/blob/main/ModdingGuide.md#depending-on-another-mod)

## Choose your language

Open the translator’s settings. Use **Auto** or select your language by its own name, then click **Apply**. Reopen an existing menu or conversation if its text hasn’t refreshed. Previously reviewed Russian lines are reused when their source and mod version match.

## Optional online translation

**Off by default.** Approving the mod’s network permission does not turn on translation requests. To opt in, read the information icon, check **Send missing mod text to MyMemory** and click **Apply**. The choice persists across restarts. Clear it and apply again to cancel pending work and keep saved translations.

- When an enabled Workshop mod requests a missing line, the translator can send the original text template and language pair over HTTPS. It excludes local mods, save data, dialogue history and values inserted while you play.
- [MyMemory](https://mymemory.translated.net/terms-and-conditions) stores submitted text long term, may share it with translation partners and may log your IP address. Only enable this for text you have permission to share. Switching it off cannot recall a request already sent.
- Results that pass formatting checks are saved locally for offline use. The cache has a size limit and can evict older entries. An updated mod or changed source can require a new translation. The [anonymous quota](https://mymemory.translated.net/doc/usagelimits.php) is 5,000 characters a day, with [up to 500 UTF-8 bytes per request](https://mymemory.translated.net/doc/spec.php).

## Why is some text unchanged?

The preview covers supported localization tables and selected menu and settings labels. The included tables have 3,705 entries across 11 game languages. Coverage varies by mod and language. Images, custom interfaces, long or complex lines, unsupported language pairs and unsafe formatting may be skipped. Automatic translations can be wrong. If you’re offline or out of quota, existing translations still work.

---

## Older Russian translator · 0.4.x only

The following steps and screenshots are for the [0.4.12.3 release](https://github.com/sadesguy/probably-stolen-translator/releases/tag/v0.4.12.3). Skip this section for 0.5.0. Keep just one translator in `Mods` at a time.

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

**For 0.4.x only.** [Go to the standalone 0.5.0 preview](https://sadesguy.github.io/probably-stolen-translator/en.html).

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
