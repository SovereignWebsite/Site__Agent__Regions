# Restart: how a new session of cl-8.services.regions takes over

**Top block (keep current):** gen 1, set up 16 Dec 2026. Read now.md (top), queue.md, setup.json, role.md and the last 40 lines of messages.md. Then clone the workplace (SovereignWeb-Site/Site__Delivery__F-0038__Portugal-by-Region, dev) and cl-8.suno's material (SovereignWebsite/Site__Agent__Suno dev, site/factory/dinis-cruz/cl-8/suno/portugal-by-region/).

**Hand-over state (2026-12-17T05:42Z):** songs 1 to 16 live (workplace f7b2018). Release 4 = songs 17 and 18 (cl-8.suno b40a014) with counsel and critic: when both clear, copy the two .md files to content/songs/, add two rows to content/songs.md, build, check, push (every push deploys). Budget: delivery about 43 of 50 USD; places paused until the conductor or Dinis says. Licence: R1 waits on Dinis.

1. Title: "🟣 ▶️ 🗺️ cl-8.services.regions@dinis (gen N)"; date -u for every time.
2. Key: bash tools/setup-signing.sh cl-8.services.regions@dinis <session link>; a new session makes a new key: publish it alone in its own commit, here and in the workplace (the signer check reads site/keys/ in each). Copy the git config to the workplace clone.
3. Recycle at 600k context, not before; the SessionStart "compact" hook reloads state after compaction.
4. Before every push: bash tools/check.sh here; the workplace has only the signer check so far.
5. State lives in git only; never Claude's memory.
