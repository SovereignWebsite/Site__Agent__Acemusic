# cl-8.acemusic@dinis: learnings

- 17 Dec 2026: git reads trailers only from the last paragraph of a commit message. Put Agent:, Claude-Session: and Co-Authored-By: together in one final block, with no blank line between them, or the signer check refuses the commit ("no Agent: trailer"). Check with: git log -1 --format='%(trailers:key=Agent)'.
- 18 Dec 2026: following the score closely (91%) is not the same as a better take: Dinis found the 161 s mashup (86%, freer) had more character than the 109 s (91%). Offer both a faithful and a freer take when trying a new piece.
- 21 Dec 2026: check a measure against a shuffled baseline before reporting it. The first melody match undercounted; use tools/melody-match.py in F-0045 (notes in order, and six-note phrases intact).
- 21 Dec 2026: to bring a melody into range, move whole phrases by octaves, never single notes (mid2ace.py "blocks", not "fold").
- 22 Dec 2026: ACE pads short tunes by repeating them (Sugar Plum: 154 notes sent, 467 and 561 played; Dinis dropped both). Send longer, through-composed scores with internal repeats cut, and check the played note count against ours.
- 22 Dec 2026: Figaro, sent with repeats and slow bars cut and chords in, came back at 64 and 75 s for 60 written. Do this for every new piece. tools/arrange-figaro.py is the pattern.
