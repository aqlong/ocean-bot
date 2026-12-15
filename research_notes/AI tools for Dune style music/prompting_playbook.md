# Prompting Playbook: Cinematic, Dune-Style Instrumental Scores From Text-to-Music AI (as of Dec 2026)

> **Research method and limits (read first).** All findings come from WebSearch result summaries/snippets. WebFetch failed for every host tried (elevenlabs.io, docs.cloud.google.com, kordra.io, unfilteredai.medium.com: "host not in allowed network domains"). So I could not read full pages, and no help.suno.com page showed up in any search. Most Suno-specific tips come from third-party blogs, prompt-pack sellers and SEO sites, not from Suno. Each such claim is flagged. Official sources I could see in snippets: ElevenLabs docs (best practices, composition plans), Google Vertex AI / Gemini API / Google Cloud blog (Lyria), Stability AI guides (Stable Audio 2.5/3.0). I found no Reddit thread directly. Reddit practice appears only second-hand, through a Medium roundup.
>
> **Version context.** Suno v5.5 was released March 26, 2026 ([Wikipedia via search](https://en.wikipedia.org/wiki/Suno_(platform))). Suno's **v6 family (v6, v6-wild, v6-mini) launched ~Sept 9, 2026**, and **earlier models are being retired**, so v6 is the only way to make new songs ([roo.beehiiv](https://roo.beehiiv.com/p/suno-v6-features); [Soundstock news, 2026-09-11](https://www.soundstock.com/news/2026-09-11-suno-launches-v6-ai-music-models-with-industry-partnerships-and-new-editing-features); [sunomaster](https://sunomaster.com/blog/suno-v6-explained)). That makes any v3/v4/v4.5/v5 tip potentially outdated. ElevenLabs Music v2 launched May 26/27, 2026 ([aimusicpreneur](https://www.aimusicpreneur.com/ai-tools-news/elevenlabs-music-v2/); [pulse2](https://pulse2.com/elevenlabs-introduces-music-v2-with-advanced-genre-switching-enhanced-editing-and-licensed-commercial-use/amp/)). Google's Lyria 3.5 arrived in Google Flow Music on July 29, 2026 ([useapi.net blog](https://useapi.net/blog/260812); [creativeainews](https://www.creativeainews.com/blog/google-flow-music-launch-lyria-3-ai-studio/)).

---

## Q1. Suno (v6, late 2026): style-prompt format, meta tags, sliders/Exclude, Personas, Extend/Replace/Cover, and stopping vocals or pop/EDM drift

### Takeaway
Use a short, front-loaded style prompt (genre, mood and tempo first, roughly 100–250 characters) that names concrete instruments and literally says "instrumental, no vocals". Turn on the Instrumental toggle as well, and put the things you don't want (EDM drops, pop vocals, rock guitar, supersaw) in the **Exclude Styles** field, not as "no X" in the prompt. Lower or zero the new v6 **Variety** slider so Suno doesn't rewrite your prompt. Build length and arc with v6's 8-minute generations plus Extend → Get Whole Song, and use Replace Section or plain-language section edits for weak parts rather than re-covering the whole track. Bracket tags are only "hints". Structure tags are the most reliable, and cinematic section names (Theme / Development / Climax / Resolution) are reported to work better than verse/chorus for instrumentals. None of this is officially documented by Suno.

### Cited Findings

**v6 features relevant to a prompt-only user**
- v6 family = v6 (reliable flagship), v6-wild (experimental, takes more risks), v6-mini (faster, free). Earlier models are being retired — [roo.beehiiv "Suno v6 Is Live"](https://roo.beehiiv.com/p/suno-v6-features); [aimusicdaily](https://aimusicdaily.com/suno-v6)
- v6 adds **plain-language editing of a single section** while the rest of the track is kept. The reviewer's example: turning a chorus into a gospel choir. It also adds single-lyric fixes, mashups/sampling (combining elements from several songs, pulling an instrument out), and **image and video references** as inputs — [roo.beehiiv](https://roo.beehiiv.com/p/suno-v6-features); [eesel.ai review](https://www.eesel.ai/blog/suno-v6-review); [replayedstudio](https://replayedstudio.com/blog/suno-v6-features/)
- Advanced controls listed for v6: Vocal Gender, Duration (custom/auto), a **Max Mode toggle "for consistency across longer songs"**, and three sliders: **Weirdness** and **Style Influence** (both default 50%) plus a new **Variety** slider — [search summary of v6 coverage: beevaults / sunomaster / replayedstudio](https://beevaults.com/suno-v6/). (A separate search found nothing that explains Max Mode in detail, so its effect is unverified.)
- **All v6 models generate up to 8 minutes per generation**, "according to official Suno information" (as reported second-hand) — [rewave.net](https://rewave.net/blog/how-to-make-a-suno-song-longer); [undetectr](https://undetectr.com/blog/suno-extend)
- v6 is the first Suno release trained with licensed music from Warner Music Group, BMG and Believe — [Soundstock](https://www.soundstock.com/news/2026-09-11-suno-launches-v6-ai-music-models-with-industry-partnerships-and-new-editing-features)
- Caveat from reviewers: the **Variety slider "quietly rewrites your style prompts unless you turn it off"**. One guide says setting Variety to 0 keeps full control of your style tags — [sunowatermarkremover "Why v6 Keeps Rewriting Your Prompt"](https://sunowatermarkremover.com/blog/suno-sliders/); [eesel.ai](https://www.eesel.ai/blog/suno-v6-review)
- Plan access conflicts: one source says v6 and v6-wild need Pro/Premier, another says v6 models are available to all users with the full feature suite unlocked for Pro/Premier — [rewave.net](https://rewave.net/blog/how-to-make-a-suno-song-longer); [beevaults](https://beevaults.com/suno-v6/) (unresolved conflict)

**Style-prompt length and format**
- Length advice conflicts: 80–140 characters (warning that >200 tends to cause ignored instruments), or 120–250 characters (~20–45 words). One analysis of 10,000 prompts found a median of 187 characters — [roo.beehiiv best v6 prompts](https://roo.beehiiv.com/p/best-suno-ai-prompts-v6); [hookgenius v6 prompt guide](https://hookgenius.app/learn/suno-prompt-guide-2026/); [mysoniq](https://www.mysoniq.com/blog/suno-prompt-guide)
- The hard limit is reportedly ~1,000 characters on v6 (third-party testing; Suno hasn't published it) — same search set ([roo.beehiiv](https://roo.beehiiv.com/p/best-suno-prompts-v6))
- **Front-load**: genre and tempo in the first ~30–60 characters — same search set ([randomprompts v6](https://randomprompts.org/suno-v6-prompt-generator); [songaifarm](https://www.songaifarm.com/blog/suno-prompts-v5-5))
- Commonly cited compact cinematic example: **"epic cinematic orchestral, tense then triumphant, string ostinato, brass swells, taiko drums, choir, instrumental, 90 BPM"** — [scholarsail cinematic Suno examples](https://scholarsail.com/tools/music-prompt-studio/suno/cinematic) / [promptmake](https://promptmake.net/blog/suno-ai-prompts-genre-kits) (search summary; exact originating page not attributed)
- When a single tag holds 8+ comma-separated elements, Suno reportedly "loses priority" — [freesongwritingtools](https://freesongwritingtools.com/blog/suno-metatags-advanced/) / [hookgenius tag research](https://hookgenius.app/learn/suno-style-tag-research/) (search summary)
- Suno reportedly parses English style tags more reliably, and "Suno V5 is most sensitive to mood and style" (v5-era claim) — [memons.ai](https://memons.ai/suno-prompts-instrumental); [roo.beehiiv v5.5](https://roo.beehiiv.com/p/suno-ai-prompts-that-actually-work-in-v5-5-2026)
- Name concrete instruments and tempo rather than a generic "orchestral". Example given: **"cinematic instrumental, no vocals, slow string swell, deep piano chords, soft timpani hits, wide reverb, tempo 70 BPM, sombre mood"** — from the 2026 instrumental guides in [suno.bi](https://suno.bi/en/blog/instrumental-music-from-text-prompts-7-tips-sunomv-2026) / [lyromusic](https://lyromusic.com/prompts/instrumental) (search summary; exact page not attributed)
- Describe an **energy arc** (start sparse → build → peak at a climax), and name a clear transition point (e.g., an instrumentation change at a stated time) — same 2026 instrumental-guide search set ([melodyprompt cinematic](https://melodyprompt.com/guides/suno-ai-prompts-cinematic); [suno.hk](https://suno.hk/blog/suno-cinematic-music-prompt/))
- Typing slider values ("weirdness 20%") into the Style field does **not** move a slider; it's just more words — [suno-api.io](https://www.suno-api.io/en/blog/suno-style-influence-weirdness-settings/) / [acetaggen](https://acetaggen.com/blog/weirdness-exclude-styles-reference-suno-advanced-parameters) (search summary)

**Meta tags (bracketed, in the Lyrics box)**
- Suno has published no official meta-tag list. Community lists range from ~150 to 1,000+ tags. Structure tags are the most consistently reported as reliable — [songtoolbox](https://songtoolbox.tools/blog/suno-prompt-guide) / [roo.beehiiv meta tags "still work in v6"](https://roo.beehiiv.com/p/suno-meta-tags-list) (search summary)
- [Chorus] and **[Instrumental]** are said to be among the most reliable "strong hints". **[Instrumental Break]** is recommended over plain-text "(guitar solo)" — [sunoai-music.ai tags](https://sunoai-music.ai/blog/suno-tags) / [freesongwritingtools](https://freesongwritingtools.com/blog/suno-metatags-advanced/) (search summary)
- **[Build]** appears in tag lists next to Drop, Fade In and Swell, but no source showed test evidence that it works. **No source mentioned [Climax] as tested** in the meta-tag search. **[Big Finish]** is suggested for a climactic ending with held notes rather than a fade — same search set
- In contrast, one creator's v6 write-up ("What 10,000 prompts taught me") says that for trailer music they **replace verse/chorus with cinematic section tags: [Theme], [Development], [Climax], [Resolution]**, which "Suno follows more reliably when there are no lyrics" — [unfilteredai on Medium](https://unfilteredai.medium.com/how-to-prompt-suno-ai-in-v6-what-10-000-prompts-taught-me-487798299482) (snippet only; fetch blocked)
- Use **[Short Instrumental Intro]** rather than [Intro], because long intros can bury things (advice given in a vocals context) — [bitwize-music-studio GitHub tips](https://github.com/bitwize-music-studio/claude-ai-music-skills/blob/main/reference/suno/tips-and-tricks.md)
- Some guides put **[Instrumental]** at the start of the style prompt and **[No Vocals]** at the end. One says the v5 tag [No vocals] is stronger than leaving lyrics blank (v5-era) — [suno.bi](https://suno.bi/en/blog/instrumental-music-from-text-prompts-7-tips-sunomv-2026) / [lyromusic](https://lyromusic.com/prompts/instrumental) (search summary)

**Getting instrumental-only output**
- Leaving the lyrics box empty doesn't reliably prevent singing. Write "instrumental" and "no vocals" in the style text, also turn on the Instrumental toggle, and regenerate if a stray voice appears — [suno.bi](https://suno.bi/en/blog/instrumental-music-from-text-prompts-7-tips-sunomv-2026); [lyromusic](https://lyromusic.com/prompts/instrumental); [memons.ai](https://memons.ai/suno-prompts-instrumental)
- Guides describe an Instrumental toggle that also keeps Cover and Extend output vocal-free. Its location is described differently: next to the Lyrics button, or under Advanced / More Options — [bmushsoftmusic](https://bmushsoftmusic.com/suno-cover/); [suno.ing](https://suno.ing/blog/suno-extend-remix-guide/) (conflicting UI descriptions)

**Exclude Styles and sliders**
- **Exclude Styles** sits under Advanced Options in Custom mode. It is "parsed differently" and respected more consistently than typing "no drums" in the Style field — [acetaggen](https://acetaggen.com/blog/weirdness-exclude-styles-reference-suno-advanced-parameters); [rareconnections custom mode](https://www.rareconnections.io/suno-custom-mode-guide). One source says it's Pro/Premier-only, which conflicts with others and may be outdated (same search set)
- Use short comma-separated exclusions ("EDM, dubstep, drops"), not sentences. **Warning: excluding a broad term like "electronic" can strip out synth pads too.** That matters for a Dune-style score, which depends on synths and drones — [tinystudio.fm Exclude Styles cookbook](https://tinystudio.fm/guides/exclude-styles-cookbook/)
- An r/SunoAI-practice roundup says users who skip the exclusion box "often get unwanted guitar solos or EDM drops" — [Medium: "Suno Reddit Tips and Prompts"](https://medium.com/@aitooldiscovery/suno-reddit-tips-and-prompts-what-r-sunoai-users-actually-do-65b59d51bcad)
- A cinematic guide's sample exclusions: **pop vocals, EDM drops, rock guitars, busy melodies**. It also warns that a vague "epic cinematic music" prompt gives extra layers and a generic trailer feel, and advises naming a substyle (e.g., epic trailer vs. suspense underscore) — [Jack Righteous cinematic guide](https://jackrighteous.com/en-us/blogs/guides-using-suno-ai-music-creation/what-is-cinematic-music-suno-ai-guide)
- Negative phrases a v6 user lists for trailer music: **"no generic EDM drop", "no supersaw preset sound"** — [unfilteredai on Medium](https://unfilteredai.medium.com/how-to-prompt-suno-ai-in-v6-what-10-000-prompts-taught-me-487798299482)
- **Weirdness** runs from Safe to Chaos, and 50% is "the normal expected result" (Suno docs quoted second-hand). Recommendations vary: ~20–50% for radio-friendly, 40–60% default. **Style Influence** runs from Loose to Strong; suggested starting points vary from ~50–70% to 70–90% — [suno-api.io](https://www.suno-api.io/en/blog/suno-style-influence-weirdness-settings/); [sunostyles](https://sunostyles.com/blog/understanding-suno-parameters); [blakecrosley](https://blakecrosley.com/blog/suno-style-field-style-influence)
- Change one slider at a time and compare — same search set ([bitwize creative-sliders](https://github.com/bitwize-music-studio/claude-ai-music-skills/blob/main/reference/suno/creative-sliders.md))

**Extend / Replace Section / Cover / Personas**
- Beyond 8 minutes: Extend from the end, use **Get Whole Song**, then extend the stitched result again. No documented limit on how many times — [rewave.net](https://rewave.net/blog/how-to-make-a-suno-song-longer)
- **Each Extend adds one section, not a whole song** — [songsmith.studio](https://songsmith.studio/blog/suno-edit-tools-replace-section) / [jackrighteous extend](https://jackrighteous.com/en-us/blogs/guides-using-suno-ai-music-creation/extend-suno-song) (search summary)
- Use **Replace Section** for a weak middle, Extend for more material or an ending, and **Cover only when the whole version needs to change**. "Do not Cover the whole song; use Replace Section / Song Editor instead." Crop and Replace Section are reportedly Pro/Premier features — [songsmith.studio](https://songsmith.studio/blog/suno-edit-tools-replace-section); [rewave.net](https://rewave.net/blog/how-to-make-a-suno-song-longer)
- Menu path described as: song's three-dot menu → Remix/Edit → Extend. Suno reportedly says v6 powers Remix & Edit (Cover, Extend, Replace Section) — [suno.ing](https://suno.ing/blog/suno-extend-remix-guide/); same search set
- Cover "takes the melody structure of an existing song and regenerates it in a new style" — [bmushsoftmusic](https://bmushsoftmusic.com/suno-cover/)
- Personas: there's little v6-specific guidance. Persona and Cover outputs have "historically carried extra restrictions on Extend". One guide says you can apply a Persona to a Cover — [civitai v4.5 guide (older)](https://civitai.com/articles/14849/ultimate-how-to-guide-to-suno-v45-personas-extend-cover-and-more); [lukashuettis](https://lukashuettis.de/en/videos/suno-ai-advanced-editing-stems-personas/) (older versions; may be outdated)
- Older (pre-v6) advice: use Extend to reach 3–4 minutes because cinematic pieces need room. v6's 8-minute generations make this less necessary — [melodyprompt](https://melodyprompt.com/guides/suno-ai-prompts-cinematic) (search summary)
- Reviewers warn that a sound you got on an older model must now be recreated on v6 with new prompts — [eesel.ai](https://www.eesel.ai/blog/suno-v6-review)

### Inferences
- **Recommended v6 starting settings for this use case** (my synthesis of the sources above, not tested): v6 (not v6-wild) for the first pass; Instrumental toggle ON; Variety 0; Style Influence ~65–80%; Weirdness ~35–50%, raising it toward 55–65% (or switching to v6-wild) only when outputs sound too stock/trailer-generic; Max Mode ON for long (4–8 min) pieces, though its effect is unverified.
- **Exclude Styles list for Dune-style work** (synthesis): `EDM, dubstep, drops, supersaw, pop, pop vocals, rap, rock guitar, guitar solo, upbeat, happy, hybrid trailer hits, sound design whooshes`. Don't exclude "electronic", "synth" or "ambient", because the target relies on synth drones and pulses ([tinystudio warning](https://tinystudio.fm/guides/exclude-styles-cookbook/)). Note that Zimmer's Dune does use "howling guitars" ([moviemusicuk](https://moviemusicuk.us/2021/10/26/dune-hans-zimmer/)), so excluding "rock guitar" rather than "guitar" leaves room for distorted textural guitar.
- **Example v6 style prompt (constructed, ~240 chars; front-loaded per sources)**:
  `dark sci-fi film score, instrumental, no vocals, 60 BPM, D minor, desert drone, contrabass duduk melody, Tuvan throat singing, ethereal female vocalise, sub-bass pulses, low brass, massive taiko, distorted textural guitar, vast reverb`
  Lyrics box (no words, tags only):
  `[Short Instrumental Intro] [Theme] [Vocalization] [Development] [Build] [Climax] [Big Finish] [Resolution] [Outro]`
  This combines tags reported to work ([Instrumental], [Big Finish], [Short Instrumental Intro], cinematic section names, [Vocalization]) with [Build], which is untested. Treat it as a hypothesis.
- **Long-piece strategy** (synthesis): generate 2–4 min "seed" pieces until one has a great opening theme. Extend from the end in one-section steps (calm → build → climax → release), describing the next section's role in the extend prompt. Use Get Whole Song. Then fix any weak section with Replace Section or v6's plain-language section edit (e.g., "make this section a hushed, wordless female vocalise over a drone"), instead of re-rolling the whole track.
- Many top "2026" Suno guides were written for v5/v5.5. Since v6 retired earlier models, tips that depend on v5 quirks (e.g., "[No vocals] is stronger than blank lyrics") should be re-tested on v6.

### Gaps
- No official Suno documentation could be retrieved; help.suno.com never surfaced in search, and every Suno claim above is third-party.
- No controlled community test was found for whether [Build], [Climax], [Choir], [Break] or [Outro] reliably change v6 output. Only the one Medium author's claim about [Theme]/[Development]/[Climax]/[Resolution] exists, and I saw it as a snippet only.
- What Max Mode actually does, and whether Personas work with instrumental-only tracks in v6, is unverified.
- Suno Studio (the DAW-like product) wasn't researched in depth; it is less relevant to a prompt-only user.

---

## Q2. What other tools' own docs recommend: ElevenLabs Music, Google Lyria (Gemini / Flow Music / Vertex), Udio, Stable Audio, AIVA

### Takeaway
The official docs agree on the basics: say "instrumental" explicitly, name specific instruments, give BPM (and key, for ElevenLabs), and describe how the piece changes over time. ElevenLabs (composition plans with per-section styles and durations) and Lyria 3 Pro (timestamped sections in the prompt) are the two tools that **officially support section-by-section structure**, which suits a quiet build → monumental climax → release arc. Google Flow Music (Lyria 3.5) now has Suno-like Extend/Replace/Cover buttons. Stable Audio 3.0 officially supports "non-lexical vocal-like textures" and inpainting. Udio's future is uncertain after the UMG settlement.

### Cited Findings

**ElevenLabs Music (Eleven Music v1/v2)**
- Official best practices: to generate without vocals, add **"instrumental only"** to the prompt. The model "accurately follows BPM and often captures the intended musical key", so include e.g. "130 BPM" and "in A minor" — [ElevenLabs best practices](https://elevenlabs.io/docs/overview/capabilities/music/best-practices) (snippet)
- The best-practices page covers: genre and creativity, instrument and vocal isolation, musical control, and structural timing and lyrics — [ElevenLabs best practices](https://elevenlabs.io/docs/overview/capabilities/music/best-practices.md)
- Third-party: the model tends to add vocals to instrumental genres, so always write "instrumental only, no vocals". Some API users also set a force-instrumental flag (not from ElevenLabs docs) — [apmonster Eleven Music guide](https://apmonster.ai/guides/eleven-music/); [typingmind skill page](https://www.typingmind.com/skills/genmedia-labs-elevenlabs-music-generation)
- **Composition plans** give "fine-grained control" over global styles, per-section local styles and lyric placement. You can generate a plan from a text prompt, then edit it before composing — [ElevenLabs composition plans](https://elevenlabs.io/docs/eleven-api/guides/how-to/music/composition-plans)
- In the newer `music_v2_5` schema, a plan is an ordered list of **max 30 "chunks"**. **The first chunk has the most influence on the song's overall mood and genre.** Chunks carry `text`, `positive_styles`, `negative_styles` and `context_adherence`. Older examples use `sections` — [ElevenLabs composition plans (zh)](https://elevenlabs.io/docs/zh/eleven-api/guides/how-to/music/composition-plans.md); [create composition plan API](https://elevenlabs.io/docs/api-reference/music/create-composition-plan.md)
- By default the model strictly follows each section's `duration_ms`. Setting `respect_sections_durations` to false **trades timing precision for better audio quality** — [ElevenLabs composition plans](https://elevenlabs.io/docs/eleven-api/guides/how-to/music/composition-plans)
- If a style references copyrighted material, the API returns a **`bad_composition_plan`** error — [ElevenLabs composition plans](https://elevenlabs.io/docs/eleven-api/guides/how-to/music/composition-plans.md)
- Music v2 (May 2026): section-level editing/inpainting (regenerate one segment, keep the rest), building section by section while keeping key and tempo consistent, genre switching inside a track, inline SFX. Max length conflicts: 5 min vs 10 min — [buildfastwithai](https://www.buildfastwithai.com/blogs/elevenlabs-music-v2-review-2026); [fullstackcreators](https://fullstackcreators.com/elevenlabs-music-v2-section-editing-ai-music-creators/); [sharkfoto](https://sharkfoto.com/ai/models/elevenlabs-music-v2/) (conflict unresolved)

**Google Lyria (Gemini app, Flow Music, Gemini API, Vertex AI)**
- Lyria 3 Pro official guide framework: **genre & style → mood → instrumentation → tempo & rhythm → vocal style & lyrics** (skip the last for instrumentals). **Name the key instruments**, or Lyria picks genre defaults — [Google Cloud blog: Ultimate prompting guide for Lyria 3 Pro](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-lyria-3-pro)
- Google's prompt guide: adding the word **"instrumental"** removes vocals entirely. Describe arrangement over time (e.g., "a solo piano opening that gives way to strings"). Give tempo/length (e.g., a 60-second track at 80 BPM) — [Google Cloud Lyria prompt guide](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/music/music-gen-prompt-guide); [eWeek on Google's 6 tips](https://www.eweek.com/news/google-6-ways-better-ai-music-gemini-lyria-3/)
- Gemini API docs: influence duration by stating it in the prompt **or by using timestamps to define structure**. The documented format puts a time range and a section label before each description. Lyria 3 Pro can make distinct verses/choruses/bridges. **Iterate on the faster `lyria-3-clip-preview` before rendering full-length with `lyria-3-pro-preview`** — [Gemini API music generation docs](https://ai.google.dev/gemini-api/docs/interactions/music-generation)
- Third-party: Lyria 3 Pro makes songs up to ~3 minutes. Timestamps are "most useful when structure matters more than vibe". Bar-count structure was reported more precise (single anecdote) — [lyria3-pro.com timestamp guide](https://lyria3-pro.com/blog/lyria-3-pro-prompt-guide); [findskill](https://findskill.ai/blog/google-lyria-3-pro-ai-music-gemini/) (non-Google sites)
- **Lyria 2 (Vertex AI, `lyria-002`)**: instrumental-only, US-English prompts, **negative prompts** supported (Google's example excludes "drums, vocals" among others), **seeds** for repeatable output, 30-second 48 kHz WAV clips. Google says more detailed prompts give "richer sonic environment and clearer progression" — [Vertex AI music prompt guide](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/music/music-gen-prompt-guide); [Lyria model reference](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/model-reference/lyria-music-generation)
- **Google Flow Music** (ex-ProducerAI/Riffusion, rebranded April 2026) has **Extend** (continues past the end in the same style/energy), **Replace** (changes one section from a text prompt, leaves the rest) and **Cover** (restyles a whole track; "keeps melody and structure" is unconfirmed). Lyria 3.5 came to Flow Music on July 29, 2026. No official public Flow Music API — [useapi.net blog](https://useapi.net/blog/260812); [pasqualepillitteri](https://pasqualepillitteri.it/en/news/8251/google-flow-music-upload-your-beats-remix); [themusic.tech review](https://themusic.tech/company/google-flow-music)
- A Flow Music editing guide advises keeping promising generations rather than discarding them, and using Replace for one section and Extend to develop a song — [Jack Righteous Flow Music editing guide](https://jackrighteous.com/blogs/music-creation-process-guide/google-flow-music-editing-guide-replace-extend-cover-2026)

**Stable Audio (Stability AI)**
- Stable Audio 2.5 is designed for tracks **up to 3 minutes**, so put everything for the full composition in the prompt. Prompt elements include primary and secondary instruments, rhythm and texture, and the guide has a heading saying **order matters** (I could not see the recommended order) — [Stability: Stable Audio 2.5 prompt guide](https://stability.ai/guides/stable-audio-25-prompt-guide)
- The stableaudio.com user guide uses labelled fields separated by "|": `Format: Solo | Instruments: … | Moods: … | BPM: 100`. Simple prompts give clean audio; complex prompts add texture/depth — [StableAudio prompt structure](https://stableaudio.com/user-guide/prompt-structure)
- **Stable Audio 3.0** can produce **non-lexical vocal-like textures** but isn't meant for intelligible vocals. The app guide says to keep prompts instrumental and specify exact duration. It supports **audio-to-audio** (seed audio + prompt + noise level; lower noise keeps more of the original rhythm/melody) and **inpainting** (regenerate a selected section, keep the rest) — [Stability: Stable Audio 3.0 prompt guide](https://stability.ai/guides/stable-audio-3-prompt-guide)
- Older Stability guidance: the models do best with descriptions based on genre, sub-genre, mood and instrument type — [stableaudio text-to-audio guide](https://stableaudio.com/user-guide/text-to-audio)
- Third-party: explicit BPM values work better than "fast"; vocal descriptions on long tracks are handled inconsistently — [picassoia blog](https://blog.picassoia.com/how-to-use-stable-audio-25-for-free) (unofficial)

**Udio**
- UMG settled with Udio. The two plan a new platform in 2026 trained on licensed UMG music. At press time Sony and Warner were still suing — [AI Music substack](https://aimusic.substack.com/p/universal-music-group-settles-major)
- Prompting (third-party): lead with genre and mood and include an instrumental tag; Udio reportedly **weights the earliest descriptors most**; for instrumentals focus entirely on instruments, arrangement and mood; the Instrumental option is "a practical control rather than a promise of zero vocal-like textures" — [memons.ai Udio cinematic](https://memons.ai/udio-prompts-cinematic); [artificial-intelligence-wiki Udio guide](https://artificial-intelligence-wiki.com/generative-ai/ai-music-generation/udio-prompt-guide/); [musci.io](https://musci.io/blog/udio-tutorial)
- Udio's extension can go **forward or backward** and blends input with output (described as different from Suno) — [niller2005 generation tips](https://niller2005.github.io/suno/guide/generation-tips.html) / workflow search set

**AIVA**
- AIVA has presets including **Modern Cinematic** and **20th Century Cinematic**, plus many orchestral/classical variants. Its cinematic/orchestral presets are called its most polished — [artificial-intelligence-wiki AIVA guide](https://artificial-intelligence-wiki.com/generative-ai/ai-music-generation/aiva-music-composer-guide/); [aisotools AIVA review 2026](https://aisotools.com/blog/aiva-review-2026)
- Pro tier: upload your own audio/MIDI as an **influence**; custom style models; MIDI export, stem separation. Influence uploads should be material you made or are authorized to use — [vidmuse AIVA review](https://vidmuse.ai/blog/aiva-ai-review); [positioniseverything AIVA review](https://www.positioniseverything.net/aiva-ai-music-generator-review-features-plans-and-limits/) (review sites of mixed quality)

### Inferences
- **ElevenLabs composition-plan skeleton for a Dune-style arc** (constructed, not tested; field names per docs):
  - Global/first chunk (most influential, so set the world here): positive_styles = "dark sci-fi film score, instrumental only, 58 BPM, in D minor, desert drone, contrabass duduk, throat singing, vast reverb"; negative_styles = "pop, EDM drop, supersaw, rock drums, lyrics, upbeat".
  - Section 1 "Desert" (~60 s): sub-bass drone, distant duduk phrases, wind-like textures.
  - Section 2 "Gathering" (~60 s): pulsing low synth ostinato, frame drums enter, wordless female vocalise.
  - Section 3 "Monument" (~45 s): full low brass, massive taiko and toms, chanting choir, distorted guitar swells.
  - Section 4 "Release" (~45 s): drums drop out, solo female vocalise over the fading drone.
  - Consider `respect_sections_durations: false` for better audio quality if exact timing doesn't matter for listening.
- **Lyria 3 Pro timestamp prompt** (constructed, following the documented "time range + section label + description" pattern): "Instrumental. Dark sci-fi desert film score, 60 BPM. [0:00–0:40] Intro: low drone, wind, distant duduk. [0:40–1:30] Build: pulsing sub-bass ostinato, frame drums, wordless female vocalise. [1:30–2:20] Climax: huge low brass, taiko, chanting choir. [2:20–3:00] Outro: drums stop, lone vocalise fades over drone." Iterate on the clip model first, per Google.
- For a non-musician who wants a reliable build → climax → release, the tools with **explicit section control** (ElevenLabs plans, Lyria timestamps) may need fewer re-rolls than Suno, where tags are only hints. Suno v6 still has the most mature Extend/Replace/Cover workflow, matched now by Flow Music.

### Gaps
- Could not read the full ElevenLabs best-practices page, Google's Lyria 3 Pro guide, or Stability's 2.5/3.0 guides (fetch blocked). Their example prompts aren't quoted verbatim.
- Whether ElevenLabs' consumer app (ElevenMusic / ElevenCreative) exposes composition plans in the UI, or only via the API, was not confirmed.
- No official Udio documentation for 2026 was found. The status and features of the post-settlement UMG/Udio platform are unclear.
- Couldn't confirm Lyria 3 / 3.5 maximum length in Flow Music, or whether Lyria rejects artist names.

---

## Q3. Artist/film names and reference audio: what's blocked, what works, what's legitimate

### Takeaway
Don't type composer or film names. Suno reportedly rejects them or silently drops them, phrases like "in the style of" are also flagged, and ElevenLabs returns an error for copyrighted style references. Describe the sound instead: era, instruments, textures, tempo, production. Suno fingerprints uploaded audio and blocks matches to known recordings, so uploading a Dune soundtrack track as reference will likely be blocked, and it would rely on copyrighted material anyway. Legitimate references are audio you made yourself (a hummed or sung melody, your own playing) or audio you have rights to.

### Cited Findings
- In Suno's style box, a real artist/band name is reportedly "either rejected or quietly dropped, leaving only the rest of the prompt" — [roo.beehiiv "Best Suno Prompts After v6"](https://roo.beehiiv.com/p/best-suno-prompts-v6) / [musicprompt.ai v6 guide](https://www.musicprompt.ai/guides/suno-v6-prompt-guide) (search summary)
- Suno's moderation filter reportedly covers names "including in phrases like 'in the style of' or 'sounds like'", and also catches well-known nicknames and initials — [lyromusic: prompt flagged for moderation](https://lyromusic.com/prompts/prompt-flagged-for-moderation)
- A community-maintained "artist blocklist" maps names to descriptive substitutes, with the standing rule "STOP and describe their sound instead" — [bitwize-music-studio artist-blocklist.md](https://github.com/bitwize-music-studio/claude-ai-music-skills/blob/main/reference/suno/artist-blocklist.md)
- Suggested replacements: era, instruments, vocal texture, production; or era, genre, tempo, instrument choices, vocal tone — [vocuno](https://vocuno.com/blog/suno-ai-prompt); [pock.net](https://pock.net/ai/music/suno-prompting-what-goes-in-styles-lyrics-and-the-advanced-controls/)
- A cinematic Suno guide lists naming famous composers, films or trailers in prompts as a beginner mistake — [Jack Righteous cinematic guide](https://jackrighteous.com/en-us/blogs/guides-using-suno-ai-music-creation/what-is-cinematic-music-suno-ai-guide)
- **Conflicting**: some guides still publish "Hans Zimmer"-named prompts (e.g., "Hans Zimmer aesthetic… taiko drums, rising strings, 88 BPM, no vocals"; "Hans Zimmer meets Thomas Newman… solo cello to full orchestra and choir"). One says a bare "Hans Zimmer" is too broad and must be paired with concrete descriptors — [raagengine](https://raagengine.com/suno-ai-prompts-guide/); [James Palm, Medium](https://james-palm.medium.com/suno-ai-exact-prompts-genre-guide-a2ddaaf20f30); [roo.beehiiv 150+ prompts](https://roo.beehiiv.com/p/150-suno-ai-prompts-that-actually-work-in-2026). Whether the name has any effect, or is dropped, isn't shown.
- ElevenLabs: a style that references copyrighted material makes the API return `bad_composition_plan` — [ElevenLabs composition plans](https://elevenlabs.io/docs/eleven-api/guides/how-to/music/composition-plans.md)
- Suno reportedly **fingerprints uploaded audio and runs speech-to-text on vocals** to match against known catalogs. Matching recordings get blocked in practice in cover/extend/remix, even when users own them (e.g., their own released songs) — [sunotoolkit](https://sunotoolkit.com/guides/suno-copyright-upload-fix); [musicologize](https://www.musicologize.com/why-wont-suno-accept-my-own-song/); [suno-api.io](https://www.suno-api.io/en/blog/suno-cover-songs-upload-rejected/) (third-party)
- Legal context: the RIAA sued Suno and Udio in 2023 over alleged infringement of sound recordings, and litigation has touched whether models can be prompted to reproduce recognizable copyrighted audio — [Wikipedia: Suno](https://en.wikipedia.org/wiki/Suno_(platform)); [sunotoolkit](https://sunotoolkit.com/guides/suno-copyright-upload-fix)
- Third-party advice: upload audio you recorded or have rights to. A copyrighted-song cover that does upload still isn't covered by commercial licensing — [sunotoolkit](https://sunotoolkit.com/guides/suno-copyright-upload-fix)
- AIVA influence uploads should be material you created or are authorized to use — [positioniseverything AIVA](https://www.positioniseverything.net/aiva-ai-music-generator-review-features-plans-and-limits/)
- Legitimate audio-conditioning options in official docs: Stable Audio 3.0 audio-to-audio with seed audio and a noise level (lower noise keeps more of the original melody/rhythm) — [Stability 3.0 guide](https://stability.ai/guides/stable-audio-3-prompt-guide). Flow Music lets you upload your own beats to remix — [pasqualepillitteri](https://pasqualepillitteri.it/en/news/8251/google-flow-music-upload-your-beats-remix). Suno v6 accepts image and video references as inputs — [roo.beehiiv v6](https://roo.beehiiv.com/p/suno-v6-features)

**"Describe the sound" vocabulary for the Dune palette (from score analyses)**
- Zimmer's Dune (2021) score: imposing blasts from a **contrabass duduk**, **pulsating synth percussion**, **howling guitars**, scraping "spice" textures, deep mesmerizing **throat singing** — [MovieMusicUK review](https://moviemusicuk.us/2021/10/26/dune-hans-zimmer/)
- Pedro Eustache played duduk and built a supersized "contrabass duduk" for Part One — [Medium: Zimmer and the duduk](https://medium.com/@GameAudio/hans-zimmer-and-the-role-of-duduk-in-dunes-score-860ec70651c5)
- Critique: the film's "Arabian" desert sound is carried by an Armenian pipe (duduk) and, in part, an Australian voice — [Exhibo substack](https://exhibo1.substack.com/p/why-dunes-desert-plays-an-armenian)
- A distinctly **electronic undertone** runs through most of the music despite the ethnic/vocal elements; reviewers mention Tuvan/Mongolian throat singing — [Wikipedia: Music of Dune (2021 film)](https://en.wikipedia.org/wiki/Music_of_Dune_(2021_film)); [raymondusrex review](https://raymondusrex.wordpress.com/2021/10/31/dune-2021/)
- Academic analysis stresses the score's "non-obviousness and subtlety" in leitmotifs and mood — [ResearchGate paper](https://www.researchgate.net/publication/366840640_Music_in_Dune_Non-Obviousness_and_subtlety_of_soundtracks_in_the_context_of_leitmotifs_and_mood_in_Dune_by_Denis_Villeneuve)

### Inferences
- **Name → description substitution table** (constructed from the score analyses above):
  - "Hans Zimmer / Dune" → "dark sci-fi desert film score, monumental, slow, low-register, sparse then overwhelming"
  - Duduk sound → "contrabass duduk, breathy low reed, mournful bending notes"
  - Vocal colour → "wordless female vocalise, keening ethereal cry, Middle-Eastern melismatic ornaments" plus "Tuvan throat singing, overtone chant, low male drone"
  - Rhythm → "pulsating synth percussion, massive taiko, frame drums, war drums"
  - Texture → "scraping metallic textures, sand-like granular noise, distorted howling guitar swells, sub-bass drones, vast reverb"
- The "Australian voice" in the Exhibo critique probably refers to Lisa Gerrard, who is credited on Dune (2021) vocals. That comes from my background knowledge, not a source retrieved here. Either way the takeaway is the same: describe "a deep, keening, wordless female voice", not a singer's name.
- The legitimate reference route for a hobbyist: hum or sing a theme into a phone and use that recording as the audio input, where supported (Suno Cover/Extend of your own upload, Stable Audio audio-to-audio, Flow Music upload, AIVA influence). Using a commercial soundtrack as input risks blocking and ToS problems, even for private listening.

### Gaps
- Couldn't retrieve Suno's ToS or help-center text on uploads or names. Whether an upload of a copyrighted soundtrack violates the ToS (rather than just being blocked) is not confirmed from a primary source here; another researcher covers terms.
- Whether Google Lyria and ElevenLabs' consumer apps block artist names in plain prompts (not just in API composition plans) wasn't confirmed.
- Not confirmed whether Suno's humming/own-melody upload works for instrumental cinematic Covers in v6.

---

## Q4. Wordless vocals (chant, ululation, ethereal female vocalise, throat singing) without invented English lyrics

### Takeaway
Treat the voice as an instrument. Describe its texture in the style prompt ("wordless ethereal soprano vocalise", "throat singing"), and keep the lyrics box free of real words: use tags like [Instrumental], [Vocalization] or [Humming], or vowel-only lines ("Ahh…"). Some tools officially support this (Stable Audio 3.0's "non-lexical vocal-like textures"). For Suno it's community lore that needs testing on v6.

### Cited Findings
- Community tag glossary: **[Vocalization]** for wordless "oohs and ahhs", **[Humming]** for wordless humming, [Instrumental] for no-vocal sections. Vocal-type tags such as **[Female Vocal] / [Soprano Vocal]** are "honored well", while subtle delivery tags are less consistent — [LyricsStudio Suno tags glossary](https://www.lyricsstudio.xyz/tools/suno-tags)
- A prompt guide pairs a cinematic style with **"wordless ethereal soprano vocal"**. Vocal descriptors go first in the Style box, with bracket tags in the lyrics box second — [roo.beehiiv vocal style prompts](https://roo.beehiiv.com/p/suno-vocal-style-prompts) (search summary)
- Putting a vowel hook like **"(Ahh ahh ahh)"** early makes vocals appear sooner. [whispered] is listed as a reliable soft, breathy tag. A [humming] tag paired with an intro line is another example — [bitwize GitHub tips](https://github.com/bitwize-music-studio/claude-ai-music-skills/blob/main/reference/suno/tips-and-tricks.md); [acetaggen vocal tricks](https://acetaggen.com/blog/vocal-trick-sheet-make-suno-sing-like-you-imagine)
- Describe vocal **texture** rather than mood, since Suno handles audible qualities better than abstract intent words — [mackcrownmastering Suno vocals](https://mackcrownmastering.com/ai-music/suno/vocals)
- Stable Audio 3.0 officially "can produce non-lexical vocal-like textures" but isn't for intelligible vocals — [Stability 3.0 guide](https://stability.ai/guides/stable-audio-3-prompt-guide)
- Udio's Instrumental option doesn't guarantee zero vocal-like textures (meaning wordless textures can appear even in instrumental mode) — [artificial-intelligence-wiki Udio guide](https://artificial-intelligence-wiki.com/generative-ai/ai-music-generation/udio-prompt-guide/)
- Background: wordless singing = "vocables" / non-lexical vocables; a vocalise is a vocal work without words — [Wikipedia: Non-lexical vocables](https://en.wikipedia.org/wiki/Non-lexical_vocables_in_music); [Wikipedia: Vocalise](https://en.wikipedia.org/wiki/Vocalise_(Rachmaninoff))
- A user-shared Suno song ("The Voice of Wade") shows a style box combining throat singing, duduk, taiko, cello and "sandworm" sub bass (alongside a Dune/Zimmer reference) — [suno.com song page](https://suno.com/song/63a8639b-dd00-46db-9dab-51ea74abe3c7) (snippet only; result quality not assessable)

### Inferences
- **Suno recipe to test** (synthesis): Instrumental toggle **OFF**, since you want a voice, but the lyrics box holds only tags and vowels, e.g.
  ```
  [Short Instrumental Intro]
  [Vocalization: wordless female, ethereal]
  Ahh... ahh... ahh...
  [Instrumental Break]
  [Humming: low male throat drone]
  Mmm... mmm...
  [Climax]
  Aaah... aaaah...
  [Outro]
  ```
  Style box: "… wordless ethereal female vocalise, Middle-Eastern melismatic ornaments, Tuvan throat singing drone, no lyrics …". Add "lyrics, English lyrics, rap, spoken word" to Exclude Styles. If it still invents words, an alternative is Instrumental toggle ON with "wordless choir pads / vocal textures" in the style, accepting lighter vocal presence. This depends on the claim that the toggle can still allow "vocal-like textures" (sourced for Udio, not Suno).
- **ElevenLabs:** describe the voice in positive_styles ("wordless female vocalise, throat-singing drone") and add "lyrics, words" to negative_styles. Leave lyrics empty for those sections (composition plans support per-section lyric placement).
- **Ululation** is a specific technique that may need explicit wording ("high trilling ululation cry"). I found no source testing it in any tool.

### Gaps
- No controlled test (Reddit or otherwise) of Suno v6's handling of [Vocalization], vowel-only lyrics or throat-singing prompts was found.
- No source tested ululation, or throat singing specifically, in any model.
- Lyria's handling of wordless vocals (adding "instrumental" removes vocals entirely, per Google) is unclear. Can you keep wordless vocals while banning lyrics? Not documented in the snippets seen.

---

## Q5. Power-user iteration workflow: generation counts, cherry-picking, extending from the best part, stitching, simple mastering/loudness

### Takeaway
Treat every prompt as a batch draw. Generate 3–5 variants per prompt, keep promising takes, change one variable (prompt or slider) at a time, then grow the best take section by section with Extend / Get Whole Song and fix weak spots with Replace Section rather than re-rolling. Do a light remaster or loudness pass only at the end. Specific community numbers ("generate 20, keep 1") and free loudness-tool advice were not found in reliable sources.

### Cited Findings
- Make **3–4 versions per prompt** because output varies widely between runs, then pick on low-end balance, tempo accuracy and structure. Apply a **subtle remaster** to the chosen version to clean up minor artifacts — [niller2005 Suno generation tips](https://niller2005.github.io/suno/guide/generation-tips.html)
- A production course recommends **3–5 variations, taking the strongest elements from each**, lists mastering as one phase of a seven-step pipeline, and advises listening on several playback systems — [findskill.ai capstone](https://findskill.ai/courses/music-production-with-ai/lesson-8-capstone)
- The workflow is framed as cycles of generation → evaluation → adjustment — [artificial-intelligence-wiki iteration workflow](https://artificial-intelligence-wiki.com/generative-ai/ai-music-generation/ai-music-iteration-workflow/); [arXiv: workflow-based evaluation of music generation systems](https://arxiv.org/html/2507.01022v1)
- Keep promising generations; use Replace to fix a section and Extend to develop (Flow Music) — [Jack Righteous Flow Music guide](https://jackrighteous.com/blogs/music-creation-process-guide/google-flow-music-editing-guide-replace-extend-cover-2026)
- Suno: Extend from the end → Get Whole Song → extend again (no documented limit); each Extend adds one section; Replace Section for the middle; avoid whole-song Cover for fixes — [rewave.net](https://rewave.net/blog/how-to-make-a-suno-song-longer); [songsmith.studio](https://songsmith.studio/blog/suno-edit-tools-replace-section)
- Long v6 songs can skip, repeat or change lyrics. A dedicated troubleshooting guide exists — [Jack Righteous v6 long-song fix](https://jackrighteous.com/en-us/blogs/guides-using-suno-ai-music-creation/suno-v6-skipping-repeating-changing-lyrics-long-song-fix) (only relevant if lyrics or vocalise lines are used)
- Change one slider at a time — [bitwize creative sliders](https://github.com/bitwize-music-studio/claude-ai-music-skills/blob/main/reference/suno/creative-sliders.md)
- Lyria: iterate on the cheap/fast clip model, then render full-length on Pro. Vertex Lyria 2 seeds give repeatable output for A/B-testing prompt changes — [Gemini API docs](https://ai.google.dev/gemini-api/docs/interactions/music-generation); [Vertex prompt guide](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/music/music-gen-prompt-guide)
- ElevenLabs v2 / Stable Audio 3.0 inpainting: regenerate only a selected segment — [buildfastwithai](https://www.buildfastwithai.com/blogs/elevenlabs-music-v2-review-2026); [Stability 3.0 guide](https://stability.ai/guides/stable-audio-3-prompt-guide)
- BandLab "Smart Tools" reportedly include Layer, Extend, Recompose, Audio-to-MIDI. No info was found on BandLab mastering/loudness targets — [Jack Righteous stems guide](https://jackrighteous.com/blogs/music-creation-process-guide/what-to-do-with-stems-ai-music) (search summary)

### Inferences
- **Suggested loop for a non-musician** (synthesis):
  1. **Palette round**: 4–6 generations of a short (~1–2 min) "theme" prompt. Keep the one with the best opening sound/theme and discard the rest.
  2. **Arc round**: Extend that take one section at a time (build → climax → release), 2–4 tries per extension, keeping the best before moving on.
  3. **Stitch**: Get Whole Song, then listen top to bottom.
  4. **Repair**: Replace Section (or a v6 plain-language section edit) on the 1–2 weakest moments.
  5. **Finish**: the built-in Remaster, if offered, then a loudness check.
  Expect roughly 15–30 generations for one finished 5–8-minute piece. This is my estimate from the per-step counts above, not a sourced figure.
- To beat the "generic trailer" sound: when takes sound stock, change one thing at a time. Raise Weirdness, try v6-wild, add a more unusual texture word ("granular sand noise", "detuned overtone drone"), or swap verse/chorus tags for Theme/Development/Climax/Resolution.

### Gaps
- No reliable source found on free loudness/mastering tools for listening (e.g., BandLab Mastering, loudness meters, LUFS targets). This needs separate verification.
- No Reddit-sourced figures on how many generations power users typically need for cinematic pieces.

---

## Q6. Documented community attempts at "Dune-style" / "Hans Zimmer-style" AI music: prompts used, what worked or failed

### Takeaway
Very little real community testing turned up. Search found no Reddit threads on Dune-style AI music, only prompt-seller/SEO pages with "Hans Zimmer" example prompts and one public Suno song whose style box combines Dune/Zimmer references with duduk, throat singing, taiko, cello and "sandworm" sub bass. The documented guidance amounts to: a bare "Hans Zimmer" is too broad or blocked, so describe the build (solo instrument → full orchestra + choir) and the specific timbres.

### Cited Findings
- Example prompts published by guides (unverified results): a **"Hans Zimmer aesthetic"** prompt with **taiko drums, rising strings, 88 BPM, no vocals**, and a **"Hans Zimmer meets Thomas Newman"** prompt that spells out a build **from solo cello to full orchestra and choir** — [raagengine Suno prompts guide](https://raagengine.com/suno-ai-prompts-guide/); [James Palm, Medium](https://james-palm.medium.com/suno-ai-exact-prompts-genre-guide-a2ddaaf20f30)
- A bare "Hans Zimmer" is too broad. Pair it with a specific film score plus instrumentation/arrangement — [roo.beehiiv 150+ prompts](https://roo.beehiiv.com/p/150-suno-ai-prompts-that-actually-work-in-2026). Note this conflicts with reports that names are blocked or dropped ([roo.beehiiv v6 audit](https://roo.beehiiv.com/p/best-suno-prompts-v6))
- Treat an artist reference as a directional target, one reference per prompt — [randomprompts.org](https://randomprompts.org/suno-ai-prompt-generator)
- Dedicated "Hans Zimmer Style" meta-tag guide pages exist on Suno-tool sites (contents not visible; fetch blocked) — [kordra.io](https://kordra.io/knowledge/meta-tags/hans-zimmer-style); [sunoarchitect](https://sunoarchitect.com/en/guide/suno-meta-tags/hans-zimmer-style)
- A public Suno song's style box pairs "Hans Zimmer Dune" with throat singing, duduk, taiko and cello plus "sandworm" sub bass — [suno.com song "The Voice of Wade"](https://suno.com/song/63a8639b-dd00-46db-9dab-51ea74abe3c7) (no comments or quality assessment visible)
- Failure mode reported for vague cinematic prompts: extra layers and a generic trailer feel. Unwanted EDM drops or guitar solos when exclusions are skipped — [Jack Righteous](https://jackrighteous.com/en-us/blogs/guides-using-suno-ai-music-creation/what-is-cinematic-music-suno-ai-guide); [Medium r/SunoAI roundup](https://medium.com/@aitooldiscovery/suno-reddit-tips-and-prompts-what-r-sunoai-users-actually-do-65b59d51bcad)

### Inferences
- What separates Dune's sound from generic trailer music, per the score analyses (Q3): low-register, sparse, electronic-undertoned textures (drones, synth pulses, scraping noise) and non-Western solo timbres (duduk, throat singing, keening female voice), instead of constant string ostinatos, brass "BRAAAM" hits and supersaw risers. Prompts should therefore **lead with texture and restraint words** ("sparse", "vast", "ominous", "ritualistic", "drone") and save "epic/massive" for the climax section only. This is an inference, not tested.
- **Full constructed Suno v6 example set** (synthesis; test and adapt):
  - Style: `ritualistic dark sci-fi desert score, instrumental, 58 BPM, sparse to monumental, sub-bass drone, contrabass duduk, Tuvan throat singing, wordless female vocalise, pulsing synth percussion, war taiko, distorted guitar swells, granular sand textures, vast reverb`
  - Exclude: `EDM, drops, supersaw, pop, rap, rock drums, guitar solo, upbeat, happy, lyrics`
  - Lyrics box: `[Short Instrumental Intro] [Theme] [Vocalization] Ahh... [Development] [Build] [Climax] Aaaah... [Big Finish] [Resolution] [Outro]`
  - Sliders: Variety 0, Style Influence ~70%, Weirdness ~45%. Model: v6 first, v6-wild if the results sound stock.

### Gaps
- No Reddit, Discord or YouTube-comment evidence on what worked or failed for Dune-style prompts was retrievable. Searches returned no r/SunoAI, r/udiomusic or r/filmscores threads.
- Couldn't verify whether the "Hans Zimmer" style pages (kordra.io, sunoarchitect) report the name working in v6 or recommend substitutions.
- No YouTube tutorials on "Dune AI music" surfaced in search.
