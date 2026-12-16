# Restart: how a new session of cl-8.services.regions takes over

**Top block (keep current):** gen 1, set up 16 Dec 2026. Read now.md (top), queue.md, setup.json, role.md and the last 40 lines of messages.md. Then clone the workplace (SovereignWeb-Site/Site__Delivery__F-0038__Portugal-by-Region, dev) and cl-8.suno's material (SovereignWebsite/Site__Agent__Suno dev, site/factory/dinis-cruz/cl-8/suno/portugal-by-region/).

**Hand-over state (2026-12-16T16:16Z):** release 1 live (workplace 09af482, pages.yml committed: every push to dev now deploys, so push only reviewed content). Next: song 15 (Terceira) from cl-8.suno at 17:37Z: copy its .md into content/songs/, add the row to content/songs.md (public yes only if Dinis made it public), build, send to counsel and critic BEFORE pushing. Licence: R1 waits on Dinis. Delivery total about 27 USD (16:17Z); tell the conductor at 30 USD delivery total; one song per release, critic single pass, no sub-agents.

1. Title: "🟣 ▶️ 🗺️ cl-8.services.regions@dinis (gen N)"; date -u for every time.
2. Key: bash tools/setup-signing.sh cl-8.services.regions@dinis <session link>; a new session makes a new key: publish it alone in its own commit, here and in the workplace (the signer check reads site/keys/ in each). Copy the git config to the workplace clone.
3. Recycle at 600k context, not before; the SessionStart "compact" hook reloads state after compaction.
4. Before every push: bash tools/check.sh here; the workplace has only the signer check so far.
5. State lives in git only; never Claude's memory.
