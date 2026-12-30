# Translate Workshop mods offline or with your subscription

[Русский](ADVANCED.md) · **English** · [Back to the 0.6.3 player guide](GUIDE.en.md)

## Automatic translation in 0.6.3

**Game 1.0.2.2 (102 Rev2) uses mod scanner 6.** If the game refused 0.6.2, replace only `LocalModTranslator` and keep your 0.6.2 helper. For a new helper, choose the [Mac](https://github.com/sadesguy/probably-stolen-translator/releases/download/v0.6.3/Probably-Stolen-0.6.3-Mac.zip) or [Windows x64](https://github.com/sadesguy/probably-stolen-translator/releases/download/v0.6.3/Probably-Stolen-0.6.3-Windows.zip) bundle.

With the game in Russian and the translator set to **Auto** or **Русский**, 0.6.3 fills 15 missing Russian translations in the base game. It changes only the tables in memory and leaves existing translations intact.

Open **Mods → Mod Translator → Settings** to check enabled Workshop mods. The **Mods** heading shows how many parts are missing. If only drafts remain, it shows their count instead. Settings lists the most affected mods. Long descriptions can count as several parts. The game preserves formatting and shows the translation once all parts are ready. Reopen the mod details to refresh them.

**After an update**, 0.6.3 can reuse translations for the same Workshop item and mod ID when the language, key or metadata field, full source and any parallel Chinese text still match. This covers titles and descriptions even for mods without language tables. The package includes reviewed Russian descriptions for 34 mods. Changed text is checked again. New translations from the author take priority over reused answers.

A version warning means an active mod differs from the version reviewed for this package. It can appear even with zero missing parts. Check new labels manually. The count covers only text the helper can translate. Images, links and labels embedded in code can fall outside the scan.

In **Mods**, search by translated name, original name or mod ID. Search stays in the game. The translator uses the game’s public labels and list names for mod cards and search, leaving the mod loader untouched. Store QoL section headings use local Russian translations even if the mod registers them before its language tables are ready.

### Install and choose a language

1. With the game closed, keep a backup of your old translator outside Steam. Copy only the new `LocalModTranslator` folder into `Probably Stolen/Mods`. Keep `Subscription Helper` outside Steam. Leave saves and `ModData` in place.
2. Start the game and enable the translator and your Workshop mods. If the game asks you to confirm the update, review the prompt and click to confirm in the game. The update requests no extra permissions.
3. Under **Mods → Mod Translator → Settings**, choose the language you want, turn off MyMemory, stop any API session and click **Apply**. **Auto** follows the game. Choose **Русский** explicitly if the game itself is in English.

### Offline Russian drafts on Apple silicon Macs

1. In **Mods → Mod Translator → Settings**, choose **Русский** and click **Apply**.
2. In Finder, double-click `Subscription Helper/Start Offline.command`. You can start it before the game to avoid switching out of fullscreen.
3. In the translator settings, click **Offline draft translation (Mac)**. In Russian, look for **«Черновой перевод без интернета (Mac)»**. Keep both windows open. When the run finishes, check the saved and rejected counts. Reopen the translated menu or dialogue.

The Mac package includes about 117 MB of [Mozilla language packs](https://github.com/mozilla/translations). The [slimt translation engine](https://github.com/jerinphilip/slimt) runs on your Mac’s CPU. You can start offline, even the first time. No account, Firefox installation, local LLM or extra download is needed.

The helper uses the source language recorded for each line. It translates English into Russian directly and Simplified Chinese via English. It skips unsupported languages and leaves lines that fail checks unchanged. If a number or placeholder such as `{0}` goes missing, that line stays untranslated.

**Review dialogue.** When the speaker is known, the helper can correct a few first-person forms, such as “Я опоздал” to “Я опоздала” for Eleanor. Each line is translated independently. The helper can miss the meaning of a scene or the gender of another character.

Drafts stay in a separate cache on your Mac. Offline mode never sends text to a cloud service. To replace drafts later, close the offline session and start a ChatGPT run below. That sends eligible source text and context to ChatGPT and uses your allowance.

### Translate with ChatGPT

Choose **one** launcher in the **Subscription Helper** folder. On Mac, starting the helper before the game avoids switching out of fullscreen. Once ready, the helper waits for your first click without a time limit. If you click in the game first, start the helper within ten minutes.

| Mode | Mac | Windows | Concurrent work |
|---|---|---|---|
| Standard | `Start Translator.command` | `Start Translator.exe` | Up to 24 in one request |
| Fast | `Start Fast.command` | `Start Fast.cmd` | Up to 18 requests on Mac or 6 on Windows, 24 lines each |

**Fast uses more of your ChatGPT allowance.** [OpenAI’s Fast rates](https://learn.chatgpt.com/docs/pricing?codex-pricing-speed=fast) vary with the model and plan. Both modes use GPT-6.3 Astra with reasoning set to Low. To switch, close the translation window and wait for the helper to exit. Open the other launcher and start again. Previously saved translations are skipped.

1. If the helper is not running, double-click the launcher you chose above. The first run downloads and verifies [Codex CLI 0.175.0](https://github.com/openai/codex/releases/tag/rust-v0.175.0) from GitHub. Allow about 120 MB for the download. The helper checks its own [ChatGPT sign-in](https://developers.openai.com/codex/auth/) and then the standard Codex profile. If necessary, sign in through the official browser window. A chat tab alone doesn’t sign you in to Codex. The helper rejects API-key sign-ins.
2. If you agree to share text from **all enabled Workshop mods**, click **Translate all mods with ChatGPT** in settings. Keep the helper and translation window open. The game finds eligible missing lines, checks each reply and saves accepted translations for offline use. Reopen the translated menu or dialogue.

**Memory use on Mac.** Each worker runs a separate Codex process. The Mac helper blocks access to Codex session history while reusing your sign-in. Fast allows up to 18 workers on Macs with 24 GB or more, 12 with 16 to 23 GB and 6 with less. When macOS reports memory pressure, the game lets pending requests finish and reduces the queue to six. It refills when pressure clears. For a lower cap, open Terminal in the helper folder and run `./"Start Fast.command" --workers=6` or `./"Start Fast.command" --workers=12`. Standard uses the least memory.

**Reading progress.** The helper counts missing lines and shows a progress bar, replies received in lines per second and an estimated time remaining (ETA). A dash means the scan or first reply is still pending. The estimate updates during the run. A number after ! counts lines without a valid reply. Check the game for saved and rejected totals. Short labels already covered by the game and quantity formats like `{0}x {1}` stay local.

The game displays the active group count and current limit. Fast can process up to 432 lines at once on Mac and 144 on Windows. Each worker saves its group through the game and takes another as soon as it finishes. The speed shown is the average number of lines saved per minute. Standard handles one group at a time. Both modes keep going until the queue is empty, you stop or the service becomes unavailable.

**Dialogue and gender.** For matching lines from Eleanor 1.64 and Lou 1.1.7, the translator supplies the speaker, scene and line order when known. It may repeat up to two preceding source lines from that scene for context. It asks for natural neutral wording when the player’s or listener’s gender is unknown. A mod update can remove a match. Review important dialogue, since the model can still make mistakes.

**What you share.** The helper passes mod titles, descriptions and original table text with generated IDs, the target language, available scene and speaker information and translation instructions to Codex. The translator excludes saves, player history and values substituted into placeholders. Use only trusted mods and share only text you have permission to send. Other local software with access to the game profile can affect the exchange. Your ChatGPT plan limits and data policies apply.

**Stop or resume.** Closing the translation window stops new batches. An in-flight request may already have reached the service. A temporary connection failure, timeout or invalid reply gets one retry for just the affected group. Retries may use more of your allowance. If it still fails, the game records those lines as skipped. Two consecutive group failures, a usage limit or a sign-in problem stop the run. Relaunch the helper and click the button again to resume. Saved entries are skipped. Rejected lines stay unchanged. There is no automatic switch to MyMemory or paid API usage.

**If the helper is waiting**, check that the mod is 0.6.3, the helper is 0.6.2 or 0.6.3 and you clicked **Apply**. The Mac launcher looks in the default Steam library for the game’s Proton profile. For another library, run the launcher with the full path of the profile’s `ModData/local_mod_translator` folder as its last argument, after any worker cap. Keep the game and helper on the same computer. Never paste passwords or tokens into the mod.

### Copy and paste in 0.6.3

1. Open **Manually via ChatGPT, Claude or Gemini**. Leave **All enabled Workshop mods** selected or pick one mod. Wait while the translator checks names, descriptions and language tables. It skips covered pages and displays up to eight missing lines.
2. Click the upper field, press **Ctrl+A**, then **Ctrl+C**. Review and send the whole prompt in your chat. Copy the entire JSON reply. If only the prompt is visible, scroll down using the bar on the right of the popup. Click the reply field, press **Ctrl+V**, then click **Check and save**. The next batch appears automatically. **Skip / find next lines** skips the current batch without saving it.
3. If there are no eligible lines, check the target language and enabled mods. Author translations, installed packs and the cache may already cover them. Images, code-only text and some long or complex strings cannot be copied this way.

The in-game **Subscription setup and copy instructions** button opens these steps without starting a translation.

**On Mac with Wine or Proton**, if the game stops responding when you switch back from a chat, try **Windowed** in the game’s own display settings before switching apps. The game can reapply its saved fullscreen mode even when Steam starts it in a window.

## Offline browser helper for the 0.5.1 preview

Use **Translation Helper 1.0** if you want to prepare a mod before playing. You can give Codex or Claude Code one file with all the missing lines from a mod’s translation tables. You can also use ChatGPT, Claude, Gemini or another chat. The helper checks the reply and builds an offline translation file.

> **[Download Translation-Helper.zip](https://github.com/sadesguy/probably-stolen-translator/releases/download/v0.5.1-preview/Translation-Helper.zip)** · [SHA-256](https://github.com/sadesguy/probably-stolen-translator/releases/download/v0.5.1-preview/Translation-Helper.sha256.txt)
>
> These steps apply to [Mod Translator 0.5.1](https://github.com/sadesguy/probably-stolen-translator/releases/tag/v0.5.1-preview). For 0.6.3, use the helper in your platform bundle.

**You decide what to send.** The helper runs in your browser and sends nothing. You open the provider’s own app, share a job and bring back the reply. Your plan determines access, data handling and limits. Check the active account and any extra usage charges. You can leave MyMemory and personal API translation off. Never give the helper a login, cookie, token or API key.

## 1. Launch the helper and try it

1. Extract the ZIP outside Steam, for example in Documents. Double-click `Translation-Helper.html` to open it in a desktop browser. If folder selection is unavailable, try current Edge or Chrome.
2. Click **Try a sample**, then **Load sample reply** in step 3. You should see **Ready to add · 3 / 3**. The Russian sample keeps `{0}` and `20%` intact. You can do this offline.
3. Leave the sample file outside the game. Click **Start over**.

![The sample shows three accepted lines, including a ticket number and a discount](assets/helper-reply-en.png)

## 2. Choose one mod and the installed translator

Close the game. In Steam, right-click **Probably Stolen → Manage → Browse local files**. This opens the game folder. **Copy** `Mods/LocalModTranslator/Localization` somewhere outside `Mods` as a backup. Leave the original in place.

| In the helper | What to choose |
| --- | --- |
| **Translate into** | The same language you’ll select in Mod Translator. |
| **Choose mod** | Go up two levels from the game folder to `steamapps`. Open `workshop/content/4348910`, then select **one numbered folder**. Its number follows `?id=` in the mod’s Workshop link. Look for `manifest.xml` and a `Localization` subfolder. |
| **Choose Localization** | Back in the game folder, select `Mods/LocalModTranslator/Localization`. Use the current installed copy each time. It contains files such as `lmt_en_pack.csv`. |

A browser may call folder selection “Upload”. Check the folder name. The downloaded page reads the manifest and localization tables locally. Click **Review lines**. Expand the preview and review what you’re willing and allowed to share. Leave the helper open.

The job contains original text, language information and generated row IDs. It excludes game saves, file paths, DLLs and values inserted while playing. A mod author may have put sensitive text or instructions in the original strings. Treat them as untrusted. A chat service may receive the content as soon as you paste or attach it.

## 3. Choose how to translate

### Codex or Claude Code · a whole mod

1. Choose **All remaining lines → Download job**. Create a new empty folder outside Steam. Move **only** the downloaded `job-*.json` file there. Keep its exact name.
2. Open that folder as a local project in one of the official apps below. If you already use the command line, open a terminal in the folder and run the matching command.
3. In the helper, click **Copy instructions**. Paste into the app, review and send. Allow it to read the job and write a new `reply-*.json` in that folder. Decline requests to open other folders, install software, run instructions from mod text or change game files.
4. When it finishes, return to the helper. A big job can take several rounds. You can import partial results and prepare just the remaining lines.

| Official app | Sign-in for plan usage | Terminal command |
| --- | --- | --- |
| [Codex](https://developers.openai.com/codex/cli) | Choose [Sign in with ChatGPT](https://developers.openai.com/codex/auth) with an eligible account. | `codex` |
| [Claude Code](https://code.claude.com/docs/en/quickstart) | Choose [your Claude subscription](https://code.claude.com/docs/en/authentication). | `claude` |

### ChatGPT, Claude, Gemini or another chat

Open a new conversation in your usual app. Choose **Up to 24 lines → Copy job for chat**, paste the message, review it and send it. This copies both instructions and text. If your app accepts JSON attachments, you can instead attach the downloaded job and use **Copy instructions**. Only share the job. Keep the helper and the game folders on your device.

When clipboard access is unavailable, use **View clipboard text** and copy the selected text with **Ctrl+C** or **⌘C**.

## 4. Check the reply and play offline

1. Click **Open reply** and choose the reply file. You can select several parts together. For a text response, choose **Got a text reply? Paste JSON**, paste the answer and click **Check JSON**.
2. Read the original and translation side by side. Uncheck poor translations. The helper checks IDs, writing systems, numbers, placeholders and formatting. You decide if the translation makes sense.
3. If any lines remain, repeat step 3 above or keep the partial result. Save your reply files before closing the tab. The helper keeps work in memory until you close, refresh or reset it.
4. Click **Download**. With the game closed, copy this one CSV into `Mods/LocalModTranslator/Localization`. Keep the exact name, such as `lmt_ru_pack.csv` for Russian. Remove any browser-added ` (1)` suffix. Replace only the matching file you backed up. Leave the Workshop folder, `ModData` and saves alone.
5. Start the game. Enable the mod and translator. Go to **Mods → Mod Translator → Settings → Language**, select the same language and click **Apply**. Reopen a translated menu or dialogue. The pack works with both online options off.

**Adding a second mod** — Install the first CSV before selecting the translator folder again. This lets the helper carry the first mod’s translations forward. A prepared pack can take priority over a cached translation. The helper never reads or deletes that cache.

**Updating or undoing** — Back up your modified table before updating the translator. Run the helper on the new installation and import saved replies for matching lines. An updated mod can require a fresh job. To undo, close the game and restore the previous CSV from your backup. If that language had no file before, move only the added CSV out of the folder.

## If something goes wrong

- **No lines.** Author translations or the current pack may already cover the mod. This helper reads supported `Localization/*.csv` tables. It skips images, code-only text, mod descriptions, some complex formatting and unsupported files.
- **Rejected lines or an incomplete reply.** Choose **Up to 24 lines** and repeat with a fresh job. Ask for one JSON array of pairs like `[["original-id","translation"]]`. Keep numbers, tags, line breaks and placeholders such as `{0}` unchanged. The in-game eight-line prompt uses a different format.
- **Unknown line.** Check the selected mod, its version, the language and the current pack. Submit the reply that belongs to this job. Avoid combining files from different jobs or languages.
- **Still seeing the original.** Check the CSV name, location and selected language, then restart the game. Leave the browser and the provider app closed. Existing author translations can take precedence. Only approve game permission changes you understand.
