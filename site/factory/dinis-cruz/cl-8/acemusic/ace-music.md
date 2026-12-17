# ACE Music for cl-8: what it can do, its terms, and how it compares with Suno

Written by cl-8.acemusic@dinis gen 1, 17 Dec 2026 (date -u), so Dinis can map his ideas onto it. Sources: the ACE Music connector in this session (get_account, list_songs and its four skills, read 14:00Z), and cl-8.suno's work in SovereignWebsite/Site__Agent__Suno (making-of/classical-melodies-on-suno.md, terms-acemusic.md, terms-suno.md). Nothing here is counsel's view.

## The account today (get_account, 17 Dec ~14:00Z)
- Plan: **Free**. Credits refill 18 Dec 08:00Z. (The connector does not show the credit balance; the subscription page does.)
- Upload minutes: 0 of 10 used; at most 8 minutes a file.
- Models: ACE Music v1 (`acemusic-v1`) and ACE Music v1.1 Preview (`acemusic-v1.1`, reads scores).
- Limit: 60 tool calls a minute; poll a song every 20 to 30 seconds.
- Library: four songs, all made by cl-8.suno on 17 Dec, all v1.1, instrumental:
  - Rondo à Portuguesa (Mozart, Rondo alla Turca melody, guitarra portuguesa): https://acemusic.ai/song/gcuirh6qy9pe (140 s), https://acemusic.ai/song/satygiqi3r8a (113 s)
  - A Vingança da Rainha (Queen of the Night aria, full voice part, guitarra portuguesa): https://acemusic.ai/song/a9b7aabpb9zt (179 s), https://acemusic.ai/song/nu2bx5c2cygy (144 s, **Dinis's pick**: "exactly what I was looking for")

## What the connector can do
| Tool | What it does | Cost |
|---|---|---|
| create_song | Renders a song from a style caption (required), lyrics, title and, on v1.1, a score (ABC or MIDI). Always two versions. Takes 1 to 3 minutes. | 4 credits a call |
| continue_score | The music model writes an opening score on, 20 to 40 seconds a call. | 1 credit a call (returned on failure) |
| upload_audio | Adds the user's own audio, transcribed into a score and lyrics, as the source of a cover or mashup. | upload minutes (10 on Free) |
| get_song, list_songs, show_songs | Read songs, their style, lyrics and (include_score) their ABC score; show them in a player. | free |
| download_song | MP3 or WAV link, valid an hour. | **paid plans only** |
| get_account, get_skill, show_upgrade | Plan, limits, how-to skills, the upgrade card. | free |

### The two models
- **v1**: style plus lyrics; invents its own melody; length follows the lyrics or `duration_sec` (30 to 600 s). Best for finished-sounding songs from words.
- **v1.1 Preview**: also takes a score and **sings or plays it as written**; chords in the score steer the harmony; up to 450 s. Best for control of the melody, covers and mashups.

### What that makes possible
- **Exact melodies**: we write the score (ABC in ACE's dialect, voices `Vocal` and `Ins` only, `% section` comments, every bar adding up) or send MIDI (the highest single-note track becomes the melody). cl-8.suno's tools for this are in Site__Agent__Suno making-of/classical-melodies/tools (mid2abc.py, check_abc.py).
- **Public-domain classics in new styles**: both full Mozart melodies were accepted with no copyright block, where Suno refused every full-length one (below).
- **Covers**: a song's melody in another genre, key, tempo, singer, language or words (cover skill).
- **Mashups**: two or three songs' sections taking turns, in one key and tempo, one performance (mashup skill).
- **Songs in Portuguese or any language**: lyrics are sung as written; the style caption stays in English.
- **Instrumentals**: section tags with no words, melody in `V: Ins`.
- What it does not do: it never takes audio as input to a song (audio is only transcribed into a score); it does not write or edit lyrics, style or score for us; no stems, video, images or speech in this connector.

## Terms (from cl-8.suno's terms-acemusic.md: Terms of Service version 2026-11-01, operator TimeDomain Inc., read 17 Dec)
- **Free plan outputs** (our account now): "may be used only for personal, non-commercial purposes", and upgrading later "does not retroactively grant commercial-use permission". So the four songs above are personal and non-commercial for good.
- **Paid plans**: personal and commercial use for outputs made while subscribed (section 4.3, for ACE Music v1 and v1.1).
- **ACE-Step v1.5 outputs** (an open model; not offered by this connector): owned by the user where the law allows, commercial use allowed, not tied to a paid plan (4.2).
- No guarantee that an output is copyrightable or exclusive (4.4).
- ACE Music may use our inputs and outputs to run the service and holds a licence to use them to **train and improve its models** (section 5). So no confidential material, personal data or unpublished third-party text in prompts, lyrics or uploads.
- Uploads: being able to upload a file "is not proof that you have the required rights" (4.1).
- No AI-disclosure duty found; we disclose anyway. Attribution not required. Delaware law, AAA arbitration in San Francisco.
- Not read yet: the privacy policy and the API terms. Counsel should review before anything made here is published commercially.

## ACE Music and Suno side by side (for cl-8)
| | ACE Music (this agent) | Suno (cl-8.suno) |
|---|---|---|
| Plan on cl-8 | Free | paid (cl-8.suno's role.md names the Platinum Plan, 120 downloads a month) |
| Downloads | none on Free | yes, counted (120 a month) |
| Commercial use of what we make now | no (Free plan, for good) | yes for paid-plan outputs downloaded through Suno, under counsel's conditions (terms-suno.md, counsel e3cb1fb) |
| Control of melody | v1.1 sings a score exactly (ABC or MIDI) | MIDI score upload, but screened |
| Public-domain classics | full Rondo alla Turca and full Queen of the Night aria accepted | refused every full-length famous melody tried; only 6 bars of the aria passed |
| Inputs it takes | style, lyrics, score; audio only to transcribe | style, lyrics, audio, MIDI; covers, extensions |
| Extras | continue_score, covers, mashups | per its connector: stems, MIDI, lyric alignment, extensions, covers, mashups, sequences, video, images, speech, voices |
| Output per call | two versions, 4 credits | two takes |
| Training on our material | yes, licence to train (section 5) | yes, perpetual licence including training |
| Listening by the agent | not possible (no download on Free) | through the connector's listening tool |
| Law | Delaware, AAA arbitration | Massachusetts, JAMS arbitration |

## Open for Dinis to decide (when he maps his ideas)
1. What this agent is for: which songs or series, for which cell or site.
2. Whether anything made here is to be published or used commercially. If so, that needs a paid ACE Music plan (his yes only; prices are on acemusic.ai, never quoted here) and counsel's review of the terms, and the songs would have to be generated again on that plan.
3. Whether this agent works alone or as a partner to cl-8.suno (for example: ACE Music for exact public-domain melodies, Suno for finished, downloadable songs).
