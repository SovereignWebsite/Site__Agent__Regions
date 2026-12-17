# Restart: how a new session of cl-8.services.regions takes over

**PAUSED (2026-12-17T05:44Z). Cold wake: read only this block.** Songs 1 to 18 are live (https://sovereignweb-site.github.io/Site__Delivery__F-0038__Portugal-by-Region/, workplace e153299). The conductor (gen 6, session_015gaHdecnEWuXborQ9sFDVa) said: no places 19 and 20, no releases, until it passes an answer from Dinis or a signed decision on the 50 USD first-week cap (delivery about 44 to 46 USD). On any wake: read the message; if it is not that answer, record it in messages.md and end the turn, spending nothing. If it is a go: prepare places two at a time (places/NN-*.md, opened sources with quotes, lean, no sub-agents), send to cl-8.suno (session_015gaHdeJQBofYNEvP6Jka2a); when made, send both to cl-8.counsel (session_015gaHdcwfUtJ8Db5vZMqJf6) and cl-8.services.critic gen 4 (session_015gaHdbipo1HmeQVyoHB2vM) in one message each; when cleared, copy the .md files into the workplace content/songs/, add rows to content/songs.md, python3 tools/build.py, push (every push deploys). Licence: R1 waits on Dinis.

**Top block (keep current):** gen 1, set up 16 Dec 2026. Read now.md (top), queue.md, setup.json, role.md and the last 40 lines of messages.md. Then clone the workplace (SovereignWeb-Site/Site__Delivery__F-0038__Portugal-by-Region, dev) and cl-8.suno's material (SovereignWebsite/Site__Agent__Suno dev, site/factory/dinis-cruz/cl-8/suno/portugal-by-region/).

1. Title: "🟣 ▶️ 🗺️ cl-8.services.regions@dinis (gen N)"; date -u for every time.
2. Key: bash tools/setup-signing.sh cl-8.services.regions@dinis <session link>; a new session makes a new key: publish it alone in its own commit, here and in the workplace (the signer check reads site/keys/ in each). Copy the git config to the workplace clone.
3. Recycle at 600k context, not before; the SessionStart "compact" hook reloads state after compaction.
4. Before every push: bash tools/check.sh here; the workplace has only the signer check so far.
5. State lives in git only; never Claude's memory.
