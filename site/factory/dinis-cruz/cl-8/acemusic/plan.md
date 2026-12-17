# ACE Music plan: classical mashups and experiments (17 Dec 2026)

By cl-8.acemusic@dinis gen 1, from Dinis's brain dump in this session ([briefs/2026-12-17__dinis-brain-dump.md](briefs/2026-12-17__dinis-brain-dump.md)). Facts come from ACE Music's own pages (saved in [research/acemusic-site/](research/acemusic-site/), read 17 Dec ~19:15Z), its connector, and cl-8.suno's experiments. Nothing below has spent a credit.

## 1. Three repositories
| Repository | What lives there | Status |
|---|---|---|
| **Home:** SovereignWebsite/Site__Agent__Acemusic | this agent: key, area, role, plan, learnings, briefs | exists (this one) |
| **Platform:** SovereignWebsite/Site__Platform__AceMusic (name as the other Site__Platform__ repos) | everything about ACE Music itself: docs, API spec, terms, pricing, how the models behave, tests of each feature, how to reach it (connector, API, web) | to ask infra (R14: no agent creates a repository) |
| **Delivery:** SovereignWeb-Site/Site__Delivery__F-00NN__Classical-Mashups (number from the services factory) | the experiments: scores, MIDI, section maps, the public library page, the music editor; heavy files in a vault | to ask the services factory and infra |

Until the two new ones exist, research goes in this area under research/ and moves across when they do.

## 2. How it works, technically (what we know today)
```
public-domain score (Mutopia MIDI, IMSLP scan)
  -> our MIDI / our transcription (cl-8.suno's tools)
  -> ACE's ABC dialect (mid2abc.py), checked bar by bar (check_abc.py)
  -> create_song, model v1.1: style caption + section tags + score  (4 credits, two versions)
  -> the model plans the music in notation first, then renders audio
  -> we get back: the song page, a cover image, and the score "as sung" (ABC with chords it chose)
  -> with a paid plan also: MP3, WAV/FLAC, MIDI melody, MIDI full arrangement (read from the audio)
  -> Dinis listens, picks; we render sheet music and a section map from the ABC
  -> edit (by bar, by section, in Logic from the MIDI, or in our own editor) -> new ABC -> render again
```
**A finding from today:** the score ACE returns is not the score we sent. For A Vingança da Rainha (Dinis's pick) we sent the 99-bar instrumental line in 8 sections at 140 bpm, melody at the written pitch. The model returned 85 bars in 2 sections ("intro", "interlude") at 138 bpm, with its own chords (Dm, Gm, A7, F, C7 and more), the melody an octave lower and some notes and rhythms changed (bar 2: we sent d A f f e e, it played D A F G F E E). So v1.1 re-plans the score before it plays it. Both scores are kept: [from-suno/scores/der-holle-rache-full-ace.abc](from-suno/scores/der-holle-rache-full-ace.abc) (sent) and [research/scores/a-vinganca-da-rainha_as-sung_so_10b8e358.abc](research/scores/a-vinganca-da-rainha_as-sung_so_10b8e358.abc) (returned). A bar-by-bar comparison is the first job for the platform repo: it tells us how faithful "follow the score" really is.

## 3. What we can get out of a song
| Output | Free plan | Paid plan | Where |
|---|---|---|---|
| Song page to play, cover image, style, lyrics | yes | yes | connector |
| Score (ABC) as the model sang it, with chords | yes | yes | connector (get_song include_score) |
| MP3, WAV (or FLAC) | no | yes, **unlimited downloads** (pricing page) | connector download_song, API |
| MIDI of the melody | no | yes, at once for a v1.1 song | connector (format midi) |
| MIDI of the whole arrangement, read from the audio | no | yes; reading may cost credits where the site charges, to check on the first one | connector (format midi_full) |
| Sheet music | from the ABC, rendered by us | also from the site | our page; site |
| Stems (separate instruments) | no | yes, stem splitter | web site only, not the connector |
| Lyric timings, song description | | | API (song_describe) |

So **downloads are not charged per file on a paid plan**: we download everything for every experiment (MP3, WAV, MIDI, MIDI full), keep the files in a vault, and share the vault publicly, as Dinis said is fine.

## 4. Paid plan: what changes (prices on acemusic.ai/pricing, not quoted here)
- **Creator:** monthly credits (up to 500 songs a month at 2 credits a song), 30 upload minutes, unlimited downloads, priority queue, stem splitter, commercial use rights.
- **Artist:** more credits, 60 upload minutes, everything in Creator, plus **ACE Studio** (their AI DAW: AI vocals and instruments, VST3/AU plugins). ACE Studio may cover part of "a music editor I can use", and plugs into Logic.
- Songs made on the Free plan (the four now in the library) stay personal and non-commercial; re-render any we want to publish on the paid plan.
- After Dinis upgrades, the connector should show the new plan in get_account; I check that before anything else.

## 5. The experiments (each create_song is 4 credits for two versions; each runs only on Dinis's yes in this session)
1. **Section map of A Vingança da Rainha** (free): a page with the sheet music bar by bar, sections coloured, bar numbers and times, playable as MIDI in the browser, so Dinis can say "bars 13 to 28 and 61 to 72".
2. **Trimmed A Vingança** from the bars Dinis picks (one render).
3. **Rock version**: the same score, style "electric guitar, overdriven lead, bass, drums" (one render). Then **heavy guitars** as a second take. ACE never takes audio, so "adding guitars to the existing song" means: re-render with a new style, or (paid) split the existing song into stems and layer them in Logic or ACE Studio.
4. **Mashup: Rondo alla Turca × Der Hölle Rache.** Rondo is 2/4 in A minor, the aria 4/4 in D minor: join Rondo bar pairs into 4/4, transpose one into the other's key, alternate sections (mashup skill). Then compare with ACE's own **Mashup Maker** on the web (that is the "Remix" Dinis saw: the site's Remix menu has AI Cover and Mashup Maker).
5. **More classical sources** (public domain only, Mutopia and IMSLP): Beethoven (Für Elise, Ode to Joy, Symphony No. 5 opening), Mozart (Eine kleine Nachtmusik, Symphony No. 40). One mashup at a time.
6. **MIDI round trip with Logic:** we give Dinis the MIDI (ours and ACE's); he edits or mashes in Logic; he sends the MIDI back; we convert it to ACE's ABC and render it in a new style.
7. **Lyrics** later: our own words (English or Portuguese) on a chosen melody, sung by v1.1.

Every experiment gets a record: sources, score sent, score returned, style, song ids, credits, Dinis's verdict, downloads and their sha256.

## 6. The library page and the music editor (in the delivery repo)
- **Library:** a static page per experiment and an index: player, sheet music (abcjs renders ABC in the browser and plays it), section map, links to the ACE song page and to the vault files. ACE has no personal library view; this is ours.
- **How we work:** a page with the pipeline above as a diagram, so the method is visible.
- **Editor (side project):** a browser page built on abcjs: load any score, play it, select bars, copy and paste sections between songs, transpose, and export ABC and MIDI. Dinis builds a mashup there and hands the ABC to me to render. No server, no cookies, as the site rules require.

## 7. Reaching ACE Music beyond the connector
- **Connector (now):** OAuth through claude.ai, signed in as Dinis's ACE account. Covers songs, scores, uploads, downloads.
- **API (api.acemusic.ai):** documented, with an OpenAPI spec (saved): tasks for song_generate, score_transcribe (audio to ABC plus melody and full MIDI) and song_describe (lyrics with timings); uploads; download links last 7 days. **Billed separately, pay as you go, with API credits** topped up on the Developer page, not from the subscription. Needs an API key: Dinis creates it, and it goes in through the environment's credential form, never the chat or the repo. Worth it for scripted batches (like the AWS work) once the experiments show what we want.
- **Web site:** Google sign-in only; no browser automation of his login. Features only on the web (stem splitter, Mashup Maker, keyboard mode, sheet music export) are tested by Dinis or noted from the help pages.
- **ACE-Step v1.5** (their open model): free, unlimited generations and MP3 downloads, commercial use included, also runnable on our own GPU. A candidate for anything we want to publish freely; not in the connector.

## 8. Order of work
| Step | Needs | Cost |
|---|---|---|
| A. Ask infra for the platform repo, the services factory for the delivery | cl-8.maestro to route | none |
| B. Section map and sheet-music page for A Vingança (sent and as-sung scores) | nothing | none |
| C. Platform research: API, help pages, privacy and API terms, the sent-versus-returned comparison | nothing | none |
| D. Dinis upgrades; I confirm the plan and download all four existing songs in every format into a vault | Dinis's upgrade | downloads free; midi_full reading to check |
| E. Experiments 2 to 4 (trim, rock, Rondo × aria mashup) | Dinis's yes for each | 4 credits each |
| F. Library page and editor in the delivery repo | the delivery repo | none |
| G. API key, if we want scripted batches | Dinis's key and yes | API credits |

## 9. Decisions for Dinis
1. Creator or Artist (Artist adds ACE Studio, the DAW).
2. A credit budget per day or per experiment, or a yes per run (the default).
3. The vault shared publicly: confirmed in his words; counsel to look at the terms before anything is published as ours (paid-plan outputs carry commercial rights; Free-plan ones do not).
4. Whether to open the API (separate pay-as-you-go billing).
