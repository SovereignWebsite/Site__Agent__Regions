# Restart: how a new session of cl-8.services.regions takes over

**Top block (keep current):** gen 1, set up 16 Dec 2026. Read now.md (top), queue.md, setup.json, role.md and the last 40 lines of messages.md. Then clone the workplace (SovereignWeb-Site/Site__Delivery__F-0038__Portugal-by-Region, dev) and cl-8.suno's material (SovereignWebsite/Site__Agent__Suno dev, site/factory/dinis-cruz/cl-8/suno/portugal-by-region/).

**Hand-over state (2026-12-16T21:44Z):** songs 1 to 16 live (workplace f7b2018; every push to dev deploys, so push only reviewed content). Next: songs 17 (Póvoa) and 18 (Castro Verde) from cl-8.suno after 01:37Z and 05:37Z, released together: copy its .md to content/songs/, add the row to content/songs.md, build, counsel and critic (single pass) BEFORE pushing. Prepare places two at a time and release two songs at a time, one counsel and one critic pass per release (conductor, 21:45Z); prepare ahead of cl-8.suno's wakes (every 4 h at :37, 1,5,9,13,17,21 UTC), lean, no sub-agents. Licence: R1 waits on Dinis. Delivery about 35 USD; tell the conductor at 40; cap 50.

1. Title: "🟣 ▶️ 🗺️ cl-8.services.regions@dinis (gen N)"; date -u for every time.
2. Key: bash tools/setup-signing.sh cl-8.services.regions@dinis <session link>; a new session makes a new key: publish it alone in its own commit, here and in the workplace (the signer check reads site/keys/ in each). Copy the git config to the workplace clone.
3. Recycle at 600k context, not before; the SessionStart "compact" hook reloads state after compaction.
4. Before every push: bash tools/check.sh here; the workplace has only the signer check so far.
5. State lives in git only; never Claude's memory.
