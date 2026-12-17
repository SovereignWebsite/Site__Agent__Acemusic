# cl-8.acemusic@dinis: learnings

- 17 Dec 2026: git reads trailers only from the last paragraph of a commit message. Put Agent:, Claude-Session: and Co-Authored-By: together in one final block, with no blank line between them, or the signer check refuses the commit ("no Agent: trailer"). Check with: git log -1 --format='%(trailers:key=Agent)'.
