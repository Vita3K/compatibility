# compatibility

#### [Commercial game compatibility database for Vita3K.](https://github.com/Vita3K/compatibility/issues)

---

The [Compatibility web page](https://vita3k.org/compatibility.html) fetches data from this repo.

If you want to be a tester and help test games, ask us for write access on our Discord server.

> [!WARNING]
> This repository does **not** guarantee compatibility and is **not intended for Android.** Submit Android report [here](https://github.com/Vita3K/Vita3K-Android/issues).
> Reports regarding Android will be marked as off-topic.

### What NOT to post:

  * Non English comments.
  * Tech Support:
    * `How do I do/fix X?`
    * `How do I get games?`
    * `Why won't Vita3K start?`
    * `Why is Vita3K running slow/low FPS?` etc.
  * Begging:
    * `Please fix this/get it working/etc!`
    * `When/how will this be fixed?`
    * `This was my childhood game, please get it working.`
 
These comments will be deleted as soon as we find them. Android reports, requests for game downloads, tech support and begging are also hidden as off-topic automatically by the bot.

## Report guidelines:

If you can't find the game issue you want to report, please create a new one.

The following checks are performed by the bot, and those that do not meet will be automatically closed:

- The issue title must be in the format `Game title [Title ID]` (e.g. `Persona 4 Golden [PCSE00120]`).

- commit hash must like this: `Commit hash: https://github.com/vita3k/vita3k/commit/abcd1234` Don't forget to delete `[` and `]`.

- The issue must have a following status label `Nothing, Bootable, Intro, Menu, Ingame -, Ingame +, Playable`.

No checks by bots, but be sure to provide screenshots and logs.

> [!IMPORTANT]
> When updating your status, please submit screenshots and your log file. In particular, if you wish to change your status to “Playable,” please submit at least three screenshots.

### Updating labels

You can remove all old labels and give new ones by writing labels under `# Recommended labels` in the issue comment.

You can also add or remove single labels in plain words, e.g. `This is Playable now` or `Remove the black screen label`.

The bot checks the request against the screenshots and the log attached to the same comment (attach them to the comment on GitHub, links to other sites are not looked at). The log has to be of the same game. A request without them, or with ones that don't match the labels, changes nothing and is hidden as low quality. “Playable” also needs at least three screenshots: with fewer the labels stay as they are, but the comment is not hidden. Testers' comments are not checked.

## Copyright

All trademarks and copyright-written content found on this repository belong to their respective owners.

Game screenshots are the property of the game's copyright holders.
