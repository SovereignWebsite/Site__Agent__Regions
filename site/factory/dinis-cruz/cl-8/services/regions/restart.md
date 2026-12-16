# Restart: how a new session of cl-8.services.regions takes over

**Top block (keep current):** gen 1, set up 16 Dec 2026. Read now.md (top), queue.md, setup.json, role.md and the last 40 lines of messages.md. Then clone the workplace (SovereignWeb-Site/Site__Delivery__F-0038__Portugal-by-Region, dev) and cl-8.suno's material (SovereignWebsite/Site__Agent__Suno dev, site/factory/dinis-cruz/cl-8/suno/portugal-by-region/).

**Hand-over state (16 Dec ~15:57Z):** songs 1 to 14 made by cl-8.suno, sources checked (checks/), corrections sent to cl-8.suno; waiting for its fix commit. Then: copy its fixed .md files into the workplace content/songs/, write content/songs.md (table: # | [title](songs/file.md) | place | tradition | suno url | yes/no public), run python3 tools/build.py, review the diff against checks/corrections-songs-01-14.md, commit site/ + tools/ + content/ + .github/workflows/pages.yml (copied from F-0035, staged locally, not pushed), send to cl-8.counsel and cl-8.services.critic gen 4 (session_015gaHdbipo1HmeQVyoHB2vM) before release. First release: songs 1 to 15 only (conductor). Song 15 = Terceira (places/15-...), cl-8.suno's 17:37Z wake. Licence: security and JML pass, accountant conditions met (e64619b), R1 waits on Dinis. Budget: tell the conductor before passing 30 USD; cap 50 USD first week.

1. Title: "🟣 ▶️ 🗺️ cl-8.services.regions@dinis (gen N)"; date -u for every time.
2. Key: bash tools/setup-signing.sh cl-8.services.regions@dinis <session link>; a new session makes a new key: publish it alone in its own commit, here and in the workplace (the signer check reads site/keys/ in each). Copy the git config to the workplace clone.
3. Recycle at 600k context, not before; the SessionStart "compact" hook reloads state after compaction.
4. Before every push: bash tools/check.sh here; the workplace has only the signer check so far.
5. State lives in git only; never Claude's memory.
