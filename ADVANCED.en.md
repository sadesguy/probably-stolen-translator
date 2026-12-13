# Translate a Workshop mod with your subscription

[Русский](ADVANCED.md) · **English** · [Back to the 0.5.1 player guide](GUIDE.en.md)

Use **Translation Helper 1.0** if you want to prepare a mod before playing. You can give Codex or Claude Code one file with all the missing lines from a mod’s translation tables. You can also use ChatGPT, Claude, Gemini or another chat. The helper checks the reply and builds an offline translation file.

> **[Download Translation-Helper.zip](https://github.com/sadesguy/probably-stolen-translator/releases/download/v0.5.1-preview/Translation-Helper.zip)** · [SHA-256](https://github.com/sadesguy/probably-stolen-translator/releases/download/v0.5.1-preview/Translation-Helper.sha256.txt)
>
> You need [Mod Translator 0.5.1](GUIDE.en.md) to use the result. The helper is optional. The older 0.4.x local AI downloads serve a different purpose.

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
