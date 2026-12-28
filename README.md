# Summit Siege

[Play in a browser](https://og-summit-siege.tituspainework.workers.dev/) · [OG Games](https://oggames.orendrix.com/#game/summit-siege)

Duel clockwork forts across six mountain passes. Read the wind, break the terrain and choose the right shell against the computer or a friend.

## How to play

Drag to aim or use arrows to set angle and power. Pick a shell with 1–3. Fire with Space. P pauses and R restarts.

On iPhone, open the game in Safari, tap Share and choose Add to Home Screen. Other browsers may call this Install. Visit once online to cache the files. Single-player runs work offline after the install completes. The browser keeps local progress on this device. Clearing site data removes local records.

[Download the Git repository](https://og-summit-siege.tituspainework.workers.dev/source.bundle) or [get the ZIP](https://og-summit-siege.tituspainework.workers.dev/source.zip). Clone the downloaded bundle with `git clone source.bundle og-summit-siege`. To share changes, link a public fork in a contribution issue at https://github.com/tituspaine/tituspaine/issues.

## Run, test and contribute

Run `python3 -m http.server 8000 --bind 127.0.0.1` in this folder and open http://127.0.0.1:8000/. No account, external assets or runtime libraries are needed. Game logic, controls and drawing code are in [index.html](index.html). Install Git, then run `node --test test.mjs` with Node 22 or later to check the release. Build the Cloudflare Worker with `node build.mjs`. For a fork, set your own Worker name in wrangler.jsonc and use your own Cloudflare account.

Before a pull request, try a complete round with touch and keyboard, pause, restart, rotate the device and reload offline after the first visit. Change the cache version in sw.js whenever a cached file changes. Include a description, devices tested and credit names in the pull request. Keep the game free. Please include provenance and license terms for any new assets.

## Credits

An original OG Games release by Orendrix Group LLC. Creative direction by Titus Paine. Game programming and procedural artwork created with OpenAI Codex. See [the source release](https://og-summit-siege.tituspainework.workers.dev/source/) and its credits. No third-party game assets are bundled.

Released under the [Apache License 2.0](LICENSE).
