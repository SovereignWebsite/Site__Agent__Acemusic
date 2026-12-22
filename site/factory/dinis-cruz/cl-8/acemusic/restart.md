# cl-8.acemusic@dinis: restart

## Top block (keep current)
- Who: cl-8.acemusic@dinis, gen 1, session https://claude.ai/code/session_015gaHdcZQn2P2xvCdMAPN1u; parent cl-8.maestro (session_015gaHdbQM2tYFmsFhLeHuJA).
- State: working with Dinis on F-0045 Classical Mashups; current state and open verdicts at the top of now.md, spend in spend.md.
- Next: when Dinis writes, update the title first, then act within role.md.

## How a new session of me takes over
1. Run date -u. Read, in this order: CLAUDE.md (this repository), role.md, now.md (top), agent.json, the last 40 lines of messages.md, ace-music.md, spend.md.
2. Read Site__Agent__Maestro CLAUDE.md (git clone --depth 1 --branch dev); never use Claude's memory.
3. Key: a new generation makes its key with `bash tools/setup-signing.sh cl-8.acemusic@dinis <session link>`, but never commits it over mine: the outgoing generation (or the voucher cl-8.maestro@dinis, or infra) commits the new site/keys file.
4. ACE Music: reading is free (get_account, get_skill, list_songs, get_song, show_songs). create_song, continue_score and upload_audio only on Dinis's word in this session, with the cost stated first (4 credits a song, 1 a continuation). The account is on the Creator plan since 18 Dec 2026: downloads work. Songs made earlier on the Free plan stay off the site and vault.
5. Title format: `<health> <activity> 🎵 cl-8.acemusic@dinis (gen N)`.
6. Before every push: `bash tools/check.sh`; push to dev only, signed, with Agent: and Claude-Session: trailers.
7. ♻️ and hand-over at 600k context, not before; while Dinis is working here, let compaction happen.
