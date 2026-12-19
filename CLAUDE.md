# Grabber Audio Cloud: notes for Claude

- The owner is a musician, not a programmer (Windows 11, Cubase): explain things in plain language, no jargon.
- The plan for the whole cloud (all five apps) is `docs/CLOUD-PLAN.md` in Song Savant
  (https://github.com/DK7602/Song-Savant). **Read `PROGRESS.md` first** and carry on from the first unticked item,
  ticking it and committing and pushing after each piece, so a session that stops (a usage limit) picks up where it was.
- `server/`: the Cloudflare Worker (D1 + R2). Tests: `node --no-warnings server/test/unit.mjs`, and the local server
  (`QUOTA_BYTES=200000 node --no-warnings server/test/local-server.mjs 8787 &`) with `node server/test/smoke.mjs <url>`.
- `client/grabber_cloud/`: the JUCE module every app builds in (namespace `ga`). `client/tests/`: GACloudTests (pass a
  local server's url to test the syncing too). Linux needs `libcurl4-openssl-dev`.
- Never commit secrets: the Cloudflare token and account ID live only in the repository's secrets. The sync code is a
  password: never log it or put it in a file name. Never commit anything read from the owner's computer.
- Keep `README.md`'s setup steps true when the workflow or the token's permissions change.
