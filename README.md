# DDON Revival custom translations

Translations for the texts our server team added or changed (custom items, job emblems,
achievements, custom quests). The community translation
([Sapphiratelaemara/DDON-translation](https://github.com/Sapphiratelaemara/DDON-translation))
covers the original game texts and leaves these lines alone on purpose, so they live here.

## How to translate

1. Open `<Your language>/server_texts.csv` (UTF-8, comma separated, any spreadsheet app works).
2. Fill in the `translation` column. Leave `id`, `japanese` and `english` unchanged.
3. Rows with an empty `translation` are skipped, so partial work is fine.
4. Keep line breaks where the English text has them (long item descriptions wrap there).
5. Send a pull request.

`English/` and `Japanese/` start with the text that is in the game today, so you only
need to change the lines you want to improve. In `Japanese/` some lines are still in
English because our team never wrote a Japanese version: 日本語訳の改善も歓迎します。

The launcher (1.0.11 and newer) downloads the file of the language a player picked and
writes the translations into exactly these lines. Folder names are the same as in the
community translation repository.

Some popups are sent live by the server and are not in this file. If you still see
untranslated text or boxes (□) after the next launcher start, post a screenshot in Discord.
