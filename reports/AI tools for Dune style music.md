# Rebuild Arrakis by Describing Its Sound

As of December 15, 2026, the strongest prompt-only way to get new music in the mould of Hans Zimmer's *Dune* (2021) and *Dune: Part Two* (2024) is **Suno v6 on the Pro plan (about $10 a month)**. Feed it prompts that describe the Dune palette rather than name it: a wordless female voice, duduk, throat singing, fuzz-distorted cello, scraped metal, sub-bass drones and "anti-groove" drums over a Phrygian-dominant drone. Pair those with an Exclude list that bans the orchestral and trailer clichés Zimmer kept out of both films. Suno leads because it ranks first on the only large blind-panel instrumental leaderboard, makes up to 8 minutes in one pass (Dune's big moments are slow builds), and gives a non-musician real controls through buttons: Exclude Styles, sliders, Extend and Replace Section. **Google Flow Music running Lyria 3.5** is the fallback and should also be your first-week tiebreaker, since it won the only cinematic head-to-head found and costs little or nothing. **ElevenLabs Music v2.5** ranks third. Set your expectations honestly. Composer and film names are blocked, the soundtrack can't be uploaded as a reference, no benchmark has tested this palette, and the original sound came from invented instruments. Aim for music that is unmistakably from that world rather than indistinguishable from Zimmer, and budget roughly 15–30 generations per finished piece (my estimate). On Part Three: you have the full album, so this is no trailer-only verdict, but the film only opens December 16–18 and its departures were deliberate. One caveat runs through everything below. The research ran on search-result snippets because page fetches were blocked, so every price, quota and version date is approximate and worth checking on the official page before you pay.

## Your target is a voice-led sound with no orchestra

The Spotify connector could list your "All Dune Music" playlist but not its tracks. This taste profile therefore rests on the Zimmer scores for Parts One and Two as a whole rather than on your exact picks. If your playlist leans one way, say more love theme or more Harkonnen, use the matching prompt in the starter kit more often.

What these scores leave out matters most for prompting. Zimmer said of the 2021 score that **"there is no orchestra anywhere"**. Its brass-like roars are electric cello or guitar, manipulated electronically ([Variety](https://variety.com/2021/artisans/awards/hans-zimmer-dune-score-1235094486/)). Of Part Two he said "it's not an orchestral score", and that apart from drums **"the only instrument you will identify is the human voice"** ([The Credits](https://www.motionpictures.org/2024/03/hans-zimmer-on-unearthing-new-sounds-for-dune-part-two/)).

That voice is specific. Zimmer spent over a year testing women's voices before settling on Loire Cotler and Lisa Gerrard. They sing chants, whispers and screams in an invented language ([Variety](https://variety.com/2021/artisans/awards/hans-zimmer-dune-score-1235094486/)). Cotler, a rhythm vocalist trained in konnakol, recorded on a laptop mic and an iPhone, and the team layered her into a **"gritty, sandy wind"** ([Berklee](https://college.berklee.edu/bt/news/loire-cotler-channels-sound-of-i-dune-i-sisterhood)).

The "brass" comes from other sources. Zimmer asked Tina Guo to make her electric cello **"sound like a Tibetan war horn"** ([Twenty Thousand Hertz](https://www.20k.org/episodes/hans-zimmers-remote-control)). By Part Two she was stepping on a fuzz pedal and, in his words, unleashing hell ([IndieWire](https://www.indiewire.com/news/general-news/hans-zimmer-dune-part-two-score-orgy-edge-of-universe-1234964802/)). Pedro Eustache built a **21-foot horn and a contrabass duduk**. Chas Smith made metal percussion from an alloy used in cryogenic tanks, then scraped and hammered it ([Movie Music UK](https://moviemusicuk.us/2021/10/26/dune-hans-zimmer/); [Sound on Sound](https://www.soundonsound.com/techniques/dune-hans-zimmer-friends)). Zimmer called the percussion an **"anti-groove"**: relentless and rumbling, not danceable ([Movie Music UK](https://moviemusicuk.us/2021/10/26/dune-hans-zimmer/)).

The "same scales" part of your brief rests on softer ground than it seems. No Zimmer interview or published score names a scale. Analysts agree on the **double harmonic / Phrygian dominant "Dune scale"**, the Hijaz sound with a flat second and a raised third ([HMC Ethnomusicology](https://hmcethnomusicology.substack.com/p/hans-zimmer)), played over drones with **"virtually no modulations"** ([Lukas Kamenski](https://www.lukaskamenski.com/post/film-score-comparison-between-dune-and-star-wars)). Zimmer says he never thought about the score in terms of themes for characters or places ([Movie Music UK](https://moviemusicuk.us/2021/10/26/dune-hans-zimmer/)). In practice the recipe is "one low drone, no key changes, a melody that sighs from the flat second down onto the root", not a chord progression. The same blog that names the Dune scale criticises the score's scalar exoticism for reinforcing Middle Eastern stereotypes ([HMC Ethnomusicology](https://hmcethnomusicology.substack.com/p/hans-zimmer)). That has a practical side for AI. Region tags like "Arabic" tend to pull output toward belly dance and pop. Mode, drone and named instruments do not.

Part Two splits the palette into distinct moods, and each comes out cleaner when you prompt it separately. Zimmer called Part Two **"quite industrial, quite mechanical, quite brutal"** ([Spitfire Audio](https://composer.spitfireaudio.com/en/articles/how-hans-zimmers-sonic-experiments-shaped-the-world-of-dune-part-two)). Critics heard "more metallic sounds for the cold Harkonnens to balance against the heated score for the Fremen" ([Cineworld](https://www.cineworld.co.uk/blog/hans-zimmer-most-powerful-dune-part-two-soundtrack-moments/)).

Against that sits the love theme, "the most conventionally melodic, intimate, and attractive part of either score" ([Movie Music UK](https://moviemusicuk.us/2024/03/08/dune-part-two-hans-zimmer/)). Zimmer first wrote it for bagpipes. It was then played on a duduk modified with PVC pipe ([Firebird](https://firebirdmagazine.com/reviews/dune2)). It swells from "Beginnings Are Such Delicate Times" into "A Time of Quiet Between the Storms" with "pounding percussion and wailing synths" ([Film Music Theory](https://filmmusictheory.com/article/music-in-the-soundtrack-of-dune-part-two/)).

The monumental moments share a shape. "Eclipse" opens on "a grainy synth vocal" before twisting "around a deep bass drone" into heavy drum hits ([Sound of Life](https://www.soundoflife.com/blogs/experiences/dune-2-hans-zimmer)). "Worm Ride" introduces the Lisan al-Gaib chant over a juddering build ([Film Music Theory](https://filmmusictheory.com/article/music-in-the-soundtrack-of-dune-part-two/)). From these descriptions I infer a **five-stage arc**:

1. A whisper or a lone drone.
2. The bass darkens.
3. A rhythmic chant enters with anti-groove drums.
4. A wall of distorted cello-horns and giant woodwinds rises over sub-bass.
5. Everything cuts to silence.

That arc is my synthesis, not a published analysis. It is the structure the starter kit asks the AI to follow.

| Dune 1/2 ingredient | Type this | Not this (pulls toward generic epic) |
|---|---|---|
| Female voices in an invented language | wordless ethereal female vocalise, whispered ritual chant | choir, angelic, hallelujah (gives a Western church choir) |
| Electric cello in place of brass | distorted fuzz cello riffs like war horns | brass section, French horns, trumpets |
| Eustache's giant winds | solo duduk, contrabass duduk, giant low woodwinds | Arabic, belly dance, ethnic fusion |
| Chas Smith's metal | scraped metal, hammered metal percussion | braam, trailer hits, riser and impact |
| Anti-groove percussion | irregular juddering drum hits, no steady beat | steady groove, rock drums, four on the floor |
| Modal drone harmony | Phrygian dominant drone, no key changes | major key, uplifting, heroic, triumphant |
| Atreides bagpipes (Part One) | slow ceremonial drone bagpipes | Celtic, Scottish, jig |
| Production | massive sub-bass, grainy sand texture, vast space | lush strings, string ostinato, piano |
| The composer or the film | describe the sound instead | Hans Zimmer, Dune (blocked or stripped) |

The irony here should shape every prompt you write. Zimmer says Part Three is **"the first one of the three that has an orchestra on it"**, while Parts One and Two "were maybe seven people, eight people" ([ABC News](https://www.abc.net.au/news/2026-12-12/hans-zimmer-interview-dune-part-three/107470884)). Yet a commonly cited compact cinematic prompt reads "epic cinematic orchestral… string ostinato, brass swells, taiko drums, choir" ([ScholarSail](https://scholarsail.com/tools/music-prompt-studio/suno/cinematic)). Cinematic guides themselves warn that a vague "epic cinematic" prompt produces a generic trailer feel ([Jack Righteous](https://jackrighteous.com/en-us/blogs/guides-using-suno-ai-music-creation/what-is-cinematic-music-suno-ai-guide)). The default recipe steers you toward the orchestral palette Zimmer only added in the score you dislike. Dropping that default does more for your prompts than adding more adjectives.

## Your Part Three verdict is fair on taste but early on context

Calling Part Three "weak" holds up better than it first looks, but it bundles two claims a mentor should pull apart.

Start with timing. WaterTower released the full 16-track, roughly 68-minute album on **December 11, 2026** ([Business Wire](https://www.businesswire.com/news/home/20261211190839/en/Dune-Part-Three-Original-Motion-Picture-Soundtrack-Music-by-Hans-Zimmer); [Apple Music](https://music.apple.com/us/album/dune-part-three-original-motion-picture-soundtrack/6836912103)). Your Spotify library has it saved alongside "Desert Chant" and "Muad'Dib" ([Spotify](https://open.spotify.com/album/7jNmgdUlhSbJd9GywXBWiq)). So you are judging the score, not a trailer. But the film opens **December 16 internationally and December 18 in North America** ([Nacionale](https://www.nacionale.com/en/articles/dune-part-three-reviews-is-dune-3-good-what-critics-say)), so you are judging it without the images it was written for.

Critics who saw the film rate the music more warmly than the one album-only pan does. Deadline counts the score as a strength ([Deadline](https://deadline.com/2026/12/dune-part-three-review-spectacular-visuals-denis-villeneuve-1237244705/)), and it earned the film's **only Golden Globe nomination** ([MovieWeb](https://movieweb.com/dune-part-three-golden-globes/)). Early reactions have been wrong before. The Part One score, which went on to win the Oscar ([Wikipedia](https://en.wikipedia.org/wiki/Dune:_Part_Two_(soundtrack))), drew complaints in 2021 that its focus on atmosphere left "little emotional core". That evidence rests on a single blog ([Raymondus Rex](https://raymondusrex.wordpress.com/2021/10/31/dune-2021/)).

The second claim, that the score is weak rather than different, runs into stated intent. Villeneuve wanted the audience **"musically destabilized and not recognize a single note from what they had heard previously"** ([Variety](https://variety.com/2026/artisans/news/hans-zimmer-dune-part-three-harry-potter-scoring-1236953555/)). Zimmer dropped Paul's heroic music because this story is about power corrupting, "not a glorious-hero story" ([Joking Joystick](https://jokingjoystick.com/pop-culture/hans-zimmer-says-dune-part-three-leaves-its-old-musical-heroics-behind/)).

The critics who share your view describe exactly those choices. Zanobard gives the album 7.5/10. It calls it "a less attention-grabbing listen" that trades Part Two's bombast for "quieter emotional moments and uneasy conspiratorial intrigue", yet still "a sublimely impactful conclusion" ([Zanobard](https://zanobardreviews.com/2026/12/12/dune-part-three-soundtrack-review/)). Qualbert, the sharpest detractor, says it "sorely lacks the distinctive melodies and emotional weight of the earlier films" ([Qualbert](https://www.qualbert.com/reviews/dune-part-three-review/)). You are in a real but smaller camp.

The honest framing is "Part Three is not the sound I want." That is all your project needs, and it doesn't depend on winning an argument about quality. A cheap test is to see the film and then re-listen. Start with "They Hate Muad'Dib Down There", a 7:17 cue credited to Lisa Gerrard ([Spotify](https://open.spotify.com/track/49lOWuz7Srf1Pmc2RXMDJx)). It is the likeliest bridge back to the Dune 1/2 voice. That is an inference from its credit, since no review describes the cue.

A better first move than generating anything is to make sure you have Zimmer's own extended Dune material. *The Dune Sketchbook* (2021) runs **101:45 across nine tracks**, including a 16:25 "Song of the Sisters" ([Film Music Reporter](https://filmmusicreporter.com/2021/09/02/the-dune-sketchbook-album-details-revealed/); [Wikiwand](https://www.wikiwand.com/en/Music_of_Dune_(2021_film))). *The Art and Soul of Dune* adds about **103 minutes** of "uniquely crafted versions" of the main themes ([Film Music Reporter](https://filmmusicreporter.com/2021/10/21/details-for-the-art-and-soul-of-dune-companion-book-soundtrack-revealed/); [Filmtracks](https://www.filmtracks.com/titles/dune21.html)). If those aren't already in your playlist, they give you about 3.5 hours of genuine Dune 1 sound, more than any AI session will.

Part Two has less extra material. There is the bonus track "Lisan al Gaib" (6:37), which Zimmer says began as a research project in playing everything on a bass ([Wikipedia](https://en.wikipedia.org/wiki/Dune:_Part_Two_(soundtrack)); [Spotify](https://open.spotify.com/track/2YF90rAMJp3QCCZN6zBXOA)). There is the re-recorded "Dune II Suite" from January 2025 ([Spotify](https://open.spotify.com/album/2JClso06MGoGSjCBkULGtP)), and there are live versions on *Hans Zimmer Live* ([No Treble](https://www.notreble.com/?p=93889)). The announced *Hans Zimmer Live – The Next Level* includes a "Dune Suite", "Seduction" and the love theme, but it isn't due until **February 19, 2027** ([Film Music Reporter](https://filmmusicreporter.com/2026/11/20/hans-zimmer-live-the-next-level-album-announced/)).

Beyond Zimmer, the best-documented neighbours share a collaborator or a director with Dune rather than a confirmed sound:

- Gerrard's work, including *Gladiator*, which she co-wrote with Zimmer ([Filmtracks](https://www.filmtracks.com/titles/gladiator.html)).
- *Blade Runner 2049* by Zimmer and Wallfisch ([The Film Stage](https://thefilmstage.com/news/listen-to-hans-zimmer-and-benjamin-wallfischs-1-5-hour-score-for-blade-runner-2049/)).
- Jóhann Jóhannsson's *Sicario* and *Arrival* for Villeneuve ([Dazed](https://www.dazeddigital.com/music/article/37410/1/johann-johannsson-no-longer-scoring-blade-runner-2049)).
- Volker Bertelmann's official *Dune: Prophecy* series score ([Film Music Reporter](https://filmmusicreporter.com/2024/11/14/hbo-dune-prophecy-volume-1-soundtrack-album-details/)).

No source compares any of these directly to Dune, so treat them as leads to sample, not sure bets.

## No benchmark has tested the sound you are chasing

The leaderboards that make Suno look like the obvious choice measure something next to your goal, not the goal itself. Artificial Analysis runs a blind-panel instrumental board, **AA-Music-Instrumental v1.1**, with 1,000 prompts across 17 genres. On it, **Suno v6 ranks first at roughly 1140–1145 Elo**. Mureka V9.5, Mureka V9 and Lyria 3 Pro are statistically tied behind it at about 1072–1082, and Eleven Music sits near 1016 ([Artificial Analysis](https://x.com/ArtificialAnlys/status/2107942662481612982); [AlphaSignal](https://alphasignal.ai/news/artificial-analysis-music-arena-v1-1-crowns-suno-v6-across-1-000-harder-prompts)). No orchestral or cinematic breakdown of that board surfaced.

The one cinematic head-to-head found ran a single dramatic **orchestral trailer** brief through five tools. Lyria 3.5 won, and the testers themselves warned against reading that as "Lyria is better" ([GoRemy](https://goremy.ai/blog/articles/ai-music-generators-compared-lyria-elevenlabs-minimax); [MindStudio](https://www.mindstudio.ai/blog/ai-music-generation-models-compared)). Orchestral trailer music is close to the opposite of Dune. **No independent test of duduk, throat singing, ululation, maqam or wordless female vocal textures in any tool turned up.** For your purposes, the rankings are a starting hypothesis. A side-by-side test judged by your own ears decides.

The sound itself is the second limit. Zimmer's team set out to "invent instruments that don't exist. Invent sounds that don't exist", building some from hardware-store PVC pipe ([YouTube](https://www.youtube.com/watch?v=JGLEVXJoetU); [The Credits](https://www.motionpictures.org/2024/03/hans-zimmer-on-unearthing-new-sounds-for-dune-part-two/)). Guo says no organic-sounding cello survives in the final score ([Twenty Thousand Hertz](https://www.20k.org/episodes/hans-zimmers-remote-control)). Text-to-music models blend sounds they have learned to link with words. One-off instruments like a 21-foot horn or a cryogenic-alloy sculpture are exactly what they can't reproduce. The best you get is a plausible stand-in such as "giant low woodwind" or "scraped metal". That mechanism is my inference, not a tested finding.

Several practical gaps follow:

- **Voices.** "Choir" will probably return a lush Western choir rather than close, breathy, rhythmic voices.
- **Themes.** The love theme recurs across several Part Two cues, but separate AI generations don't share melodies. A theme you love lives only inside the one track you keep extending.
- **Muddy low end.** Some r/SunoAI users call v6 "muddy" and "muffled" ([MusicTech](https://musictech.com/news/industry/suno-ai-update-v6/)), while early testers praised sharper, better-separated mixes ([DailyTopAI](https://dailytopai.com/article/suno-v6-early-access-a-first-look-at-the-new-generation-music-model-797.html)). A dense low-register drone-and-drums texture is exactly where muddiness would show.
- **Modes.** Mode names are only hints. ElevenLabs' docs say its model "often captures the intended musical key" ([ElevenLabs](https://elevenlabs.io/docs/overview/capabilities/music/best-practices)), which is about key, not mode. No source tests whether any tool follows "Phrygian dominant". The instruments and the drone carry the modal colour more reliably.
- **Sound stage.** The official albums came out in **Dolby Atmos** ([Qobuz](https://www.qobuz.com/us-en/album/dune-original-motion-picture-soundtrack-hans-zimmer/du4uz84qi3via)). Nothing in this research suggests any AI tool exports more than stereo, so the immersive sound stage of the albums is out of reach.

"Very similar" has to be reached by describing the sound, because every route to copying is closed:

- **Suno** reportedly rejects artist names in the style box or quietly strips them ([roo.beehiiv](https://roo.beehiiv.com/p/best-suno-prompts-v6)). Its filter also catches phrases like "in the style of" and "sounds like" ([LyroMusic](https://lyromusic.com/prompts/prompt-flagged-for-moderation)). Uploads are checked against catalogues by Audible Magic, Musixmatch and other providers, and guides warn that pitch or speed tricks breach the terms ([Veena](https://www.veena.studio/blog/suno-copyright-filter-false-positive)).
- **ElevenLabs** returns a `bad_composition_plan` error for styles that reference copyrighted material ([ElevenLabs](https://elevenlabs.io/docs/eleven-api/guides/how-to/music/composition-plans)). It reportedly blocks downloads of tracks that reference other artists' songs ([TechJack Solutions](https://techjacksolutions.com/ai-brief/elevenlabs-music-v2-5-mcp-server-ai-voice-agent-workflows/)).
- **Google** says Lyria is "designed for original expression, not for mimicking existing artists" ([Google](https://blog.google/innovation-and-ai/products/gemini-app/lyria-3/)).

Some prompt sellers still publish "Hans Zimmer" prompts, but nothing shows the name has any effect. One guide concedes that a bare "Hans Zimmer" is too broad to help ([roo.beehiiv](https://roo.beehiiv.com/p/150-suno-ai-prompts-that-actually-work-in-2026)). Describing the sound costs less than it seems. Even if Zimmer's name worked, it would point at his whole catalogue, much of it the orchestral epic sound Dune avoids (my inference).

Two legitimate reference routes remain, and both are untested for this purpose. The first is audio you made yourself, such as a melody hummed into your phone and uploaded ([sunotoolkit](https://sunotoolkit.com/guides/suno-copyright-upload-fix)). The second is an image: Suno v6 and Gemini both accept pictures as inputs, so your own desert photo can steer mood ([roo.beehiiv](https://roo.beehiiv.com/p/suno-v6-features); [Google](https://blog.google/innovation-and-ai/products/gemini-app/lyria-3/)).

## Suno v6 leads, and Lyria 3.5 settles the tie

| Rank | Tool (version, date) | Role for you | Why it ranks here | Main risk | Approx. cost (verify) |
|---|---|---|---|---|---|
| 1 | Suno v6 (Sept 9, 2026), Pro plan | Primary | #1 blind-panel instrumental Elo; 8-minute generations; Exclude Styles, sliders, Extend, Replace Section | "Muddy" v6 complaints; ~20 downloads/month on Pro; section tags are only hints | Pro ~$10/mo (~$8 annual); Premier ~$30/mo |
| 2 | Google Flow Music with Lyria 3.5 (July 29, 2026); also in the Gemini app | Fallback and week-one tiebreaker | Won the only cinematic head-to-head; documented timestamp structure; Extend/Replace/Cover; free daily credits | ~3 minutes per generation; "instrumental" strips all vocals; quotas unpublished | Free tier; ~$8/$24/$64 per month; included in Google AI plans |
| 3 | ElevenLabs Music v2.5 (Sept 2026) | Alternative if downloads or section edits matter most | Section editing; generous downloads | ~1016 Elo; "missed" on the dramatic brief tested | ~$6/$22/$99 per month (shared credits) |
| 4 | Mureka V9.5 (Aug 28, 2026) | Wildcard for one trial | Statistically tied with Lyria 3 Pro on instrumentals; cheap | No cinematic evidence | ~$9–10/mo |
| Skip | Udio | None | Good orchestral reputation | **No downloads since Oct 29, 2025** | ~$10/$30 per month |
| Skip | AIVA | None | Orchestral specialist with MIDI export | No vocals; orchestra is the wrong palette; synthetic renders without a DAW | ~€11–49/mo |
| Skip | Stable Audio 3.0, open-weight models | None | Long outputs, open weights | API, plugin or local GPU; no quality benchmark | Varies |

Suno earns the top spot on fit as well as rank. v6 launched September 9, 2026 as v6, v6-wild and v6-mini, and every model generates **up to 8 minutes** ([RouteNote](https://routenote.com/radar/suno-v6-everything-you-need-to-know-about-sunos-new-ai-music-model/); [AI Musicpreneur](https://www.aimusicpreneur.com/ai-tools/suno/)). Several Sketchbook cues run 10 to 16 minutes, so length matters here more than it does in pop. v6 also adds plain-language edits to a single section that leave the rest untouched ([eesel](https://www.eesel.ai/blog/suno-v6-review)). Its Exclude Styles field is followed more consistently than "no X" typed into the prompt ([acetaggen](https://acetaggen.com/blog/weirdness-exclude-styles-reference-suno-advanced-parameters)). For a sound defined by what it leaves out, Exclude is the most important control you have.

The costs are real. Pro is about **$10 a month** and Premier about $30. From September 3, 2026, downloads were capped at roughly **20 a month on Pro and 60 on Premier**. The free plan allows about 7 lifetime downloads, and Suno owns the songs made on it ([Dubspot](https://blog.dubspot.com/suno-studio-2-0); [TimeBinder](https://timebinder.io/blog/suno-terms-ownership-commercial-use/)). Sources conflict on whether the flagship v6 is paid-only. Either way, the free plan gets v6-mini, which is not the model at the top of the leaderboard ([eesel](https://www.eesel.ai/blog/suno-v6-review)). Twenty keepers a month is plenty for personal listening. The tighter limit is generation credits, because each finished piece takes many tries, and the research didn't establish Pro's monthly credit allowance. Check it before you subscribe. Expect the terms to keep moving, too, because UMG and Sony are still suing Suno ([Dynamoi](https://dynamoi.com/learn/ai-music-distribution/ai-music-copyright-cases-timeline)).

The case for Lyria is strong enough that you should test it in week one rather than take this ranking on trust. Lyria 3.5 reached Flow Music on July 29, 2026 and the Gemini app on September 3–4. It brings direct tempo and duration control and makes tracks of **about 3 minutes** ([Android Authority](https://www.androidauthority.com/google-lyria-3-5-launch-3692517/); [Music Business Worldwide](https://www.musicbusinessworldwide.com/watch-out-suno-google-has-upgraded-its-lyria-ai-music-model-with-more-realistic-and-emotionally-nuanced-vocals/)).

Flow Music is the renamed ProducerAI (formerly Riffusion), and it comes with Google AI Plus, Pro and Ultra plans ([9to5Google](https://9to5google.com/2026/04/20/producerai-becomes-google-flow-music/)). It offers Extend, Cover and Replace, stem separation, and a free plan with daily credits ([themusic.tech](https://themusic.tech/company/google-flow-music); [Hokai](https://hokai.io/hub/tools/google-flow-music)). Standalone plans run about $8, $24 and $64 a month ([Veena](https://www.veena.studio/blog/google-flow-music)). Google's docs support writing the structure as timestamped sections ([Gemini API docs](https://ai.google.dev/gemini-api/docs/interactions/music-generation)), which suits a build-to-climax arc.

Lyria still ranks second for two reasons. The 3-minute ceiling works against slow builds. And Google's guide says the word "instrumental" **removes vocals entirely** ([Google Cloud](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/music/music-gen-prompt-guide)), so there is no documented way to keep a wordless voice while banning lyrics.

ElevenLabs is the better pick if you mostly want many downloads and precise section fixes. Its Pro plan reportedly allows 400 lossless downloads a month and the free plan five a day ([TechJack Solutions](https://techjacksolutions.com/ai-brief/elevenlabs-music-v2-5-mcp-server-ai-voice-agent-workflows/)). Plans run roughly $6, $22 and $99 a month from a shared credit pool ([Gradually.ai](https://www.gradually.ai/en/elevenlabs-music/)). But it ranks well down the blind board, and it "missed" on the one dramatic brief tested ([MindStudio](https://www.mindstudio.ai/blog/ai-music-generation-models-compared)).

The skip list is short and firm:

- **Udio** disabled all downloads on October 29, 2025 after settling with Universal ([Music Business Worldwide](https://www.musicbusinessworldwide.com/universal-music-settles-udio-lawsuit-strikes-deal-for-licensed-ai-music-platform/)). As of mid-October 2026 no plan included them ([loop.fans](https://music.loop.fans/ai/what-happened-to-udio)), so nothing you make there can join your library.
- **AIVA** has no vocals, its strength is the orchestra Zimmer left out, and its renders "can sound synthetic" unless the MIDI goes through a DAW ([AgentCritiq](https://agentcritiq.com/review/aiva)).
- **Stable Audio 3.0** looks interesting on paper. Its Large model makes tracks of about six minutes ([TechCrunch](https://techcrunch.com/2026/05/20/stability-ai-release-a-new-audio-model-that-can-create-six-minute-songs/)), and Stability officially supports "non-lexical vocal-like textures" ([Stability AI](https://stability.ai/guides/stable-audio-3-prompt-guide)). But Large is API-only and no independent quality test exists.
- **Mureka V9.5** deserves one free trial at most. Its leaderboard tie comes with no cinematic evidence ([AIML API](https://aimlapi.com/models/mureka-v9-5)).

**Verify before paying.** Every price, download cap, plan-access rule and quota above comes from third-party reviews, because the official pricing pages couldn't be fetched.

## Starter kit: four prompts, one loop, one fallback

**Every prompt and setting below is UNTESTED.** I built them from the score analyses above and from third-party Suno guides, not from runs in any tool. Suno publishes no official tag list, and guides describe its interface labels inconsistently. Treat this kit as a strong first draft and adjust it by ear.

The kit follows reported practice:

- Keep style prompts to about 120–250 characters, with the most important words first ([HookGenius](https://hookgenius.app/learn/suno-prompt-guide-2026/)). Each style prompt below is 200–235 characters.
- Set Variety to 0, because otherwise v6 quietly rewrites your style text ([Suno sliders guide](https://sunowatermarkremover.com/blog/suno-sliders/)).
- Never exclude "electronic" or "synth", which strips the pads and drones this sound depends on ([tinystudio](https://tinystudio.fm/guides/exclude-styles-cookbook/)).
- For instrumentals, use cinematic section tags such as [Theme], [Development], [Climax] and [Resolution] instead of verse and chorus ([Medium](https://unfilteredai.medium.com/how-to-prompt-suno-ai-in-v6-what-10-000-prompts-taught-me-487798299482)).
- For voices, use [Vocalization] tags and vowel-only lines ([LyricsStudio](https://www.lyricsstudio.xyz/tools/suno-tags); [bitwize](https://github.com/bitwize-music-studio/claude-ai-music-skills/blob/main/reference/suno/tips-and-tricks.md)).

### The seven-step loop in Suno v6

| Step | Do this (buttons only) | Why |
|---|---|---|
| 1. Set up | Subscribe to Pro, open Create, switch to Custom (Advanced) mode, choose **v6** | The free plan's v6-mini is not the model that tops the leaderboard |
| 2. Paste | Paste one sub-style's Style text, Exclude Styles list and lyrics-box text below, then set the sliders from the settings table | Exclude Styles beats "no X" written in the prompt |
| 3. Palette round | Generate 4–6 takes. Judge only the first 60–90 seconds: desert or trailer? Real voice or church choir? Clear or muddy low end? Keep the best | Output varies widely between runs ([niller2005](https://niller2005.github.io/suno/guide/generation-tips.html)) |
| 4. Change one thing | If no take works, change a single thing (one slider, one word, or the model to v6-wild) and generate again | Changing several things at once hides what helped |
| 5. Arc round | From your best take, use Extend one section at a time (build, then climax, then release), retagging the lyrics box for each section's role. Try 2–4 times per section, then press Get Whole Song | Each Extend adds one section ([rewave](https://rewave.net/blog/how-to-make-a-suno-song-longer)), which gives a monumental moment its runway |
| 6. Repair | Use Replace Section or a plain-language section edit on the one or two weakest moments, for example "make this section a hushed wordless female voice over a drone" | Fixing beats re-rolling a take that is 80% right ([songsmith](https://songsmith.studio/blog/suno-edit-tools-replace-section)) |
| 7. Keep | Use Remaster if it's offered, download only finished pieces, and collect them in an "Arrakis" playlist | Pro's ~20 monthly downloads should go to finished pieces |

### Settings for each sub-style

| Setting | A. Part One mystical | B. Part Two love theme | C. Harkonnen industrial | D. Monumental build |
|---|---|---|---|---|
| Model | v6 | v6 | v6 (v6-wild if it sounds stock) | v6 |
| Instrumental switch | OFF (the voice comes from the lyrics box) | ON | ON first; OFF if the throat drone disappears | OFF |
| Variety | 0 | 0 | 0 | 0 |
| Style Influence | 70% | 70% | 75% | 75% |
| Weirdness | 50% | 40% | 55–60% | 45% |
| Duration | 6–8 min | 4–5 min | 4–5 min | 6–8 min |
| Max Mode | On (effect unverified) | On | On | On |

### A. Part One mystical: sisterhood and sandworm (UNTESTED)

Style:
```
dark ambient desert film score, slow, no steady beat, Phrygian dominant drone, wordless ethereal female vocalise, whispered ritual chant, solo duduk, deep throat singing, scraped metal, massive sub-bass, sparse to colossal
```
Exclude Styles:
```
lyrics, English words, pop vocals, church choir, brass fanfare, string ostinato, piano, EDM, drops, supersaw, rock drums, upbeat, new age
```
Lyrics box:
```
[Short Instrumental Intro]
[Theme]
[Vocalization: wordless female, ethereal]
Ahh... ahh... ahh...
[Whispered]
Shhh... ahh... shhh...
[Development]
[Humming: low male throat drone]
Mmm... mmm...
[Climax]
Aaah... aaaah...
[Resolution]
[Outro]
```
For the Atreides-arrival variant, swap "scraped metal" for "slow ceremonial drone bagpipes" and add "Celtic, jig" to Exclude Styles.

### B. Part Two love theme: desert romance (UNTESTED)

Style:
```
cinematic desert love theme, instrumental, slow 70 BPM, solo duduk melody, warm grainy synth pads, aching modal melody, bittersweet, intimate, swells to pounding frame drums and wailing distorted synths
```
Exclude Styles:
```
vocals, lyrics, piano, violin solo, string section, brass fanfare, pop ballad, belly dance, EDM, drops, supersaw, rock drums, happy
```
Lyrics box (use it only if the Instrumental switch leaves it available):
```
[Short Instrumental Intro]
[Theme]
[Development]
[Build]
[Climax]
[Resolution]
[Outro]
```
The 70 BPM is a guess. No source gives tempos for these cues.

### C. Harkonnen industrial (UNTESTED)

Style:
```
cold industrial sci-fi score, brutal, mechanical, distorted fuzz cello riffs like war horns, crushing sub-bass, hammered and scraped metal percussion, guttural throat-singing drone, irregular juddering drums, dread
```
Exclude Styles:
```
lyrics, pop vocals, heavy metal, rock drum kit, guitar solo, EDM, dubstep, drops, supersaw, brass fanfare, heroic, triumphant
```
Lyrics box (only if you turn Instrumental OFF to keep the throat drone):
```
[Short Instrumental Intro]
[Humming: guttural low male drone]
Mmm... mmm...
[Instrumental Break]
[Climax]
[Big Finish]
```

### D. Bonus: the monumental build, a worm-ride arc (UNTESTED)

Style:
```
monumental sci-fi desert score, slow build, grainy whisper over a lone drone, deep bass drone darkens, rhythmic chanted syllables, juddering anti-groove war drums, wall of distorted cello horns and giant low woodwinds, sudden silence
```
Exclude Styles:
```
lyrics, pop vocals, braam, trailer hits, brass fanfare, string ostinato, heroic, triumphant, EDM, drops, supersaw, rock drums
```
Lyrics box:
```
[Short Instrumental Intro]
[Whispered]
Shhh... ahh...
[Theme]
[Development]
[Vocalization: rhythmic chanted syllables]
Ta ka di mi... ta ka di mi...
[Build]
[Climax]
[Big Finish]
[Outro]
```
"Ta ka di mi" is a konnakol-style syllable pattern, a nod to Cotler's technique. If Suno turns it into an English-sounding chant, replace it with "Ahh...".

### When a take goes wrong, change one thing

| If you hear… | Change this one thing |
|---|---|
| A movie trailer (braams, string ostinatos, heroic brass) | Add those words to Exclude Styles, then raise Weirdness by 10 or switch to v6-wild |
| Invented English lyrics | Turn Instrumental ON, or keep only vowels in the lyrics box and add "spoken word" to Exclude Styles |
| A lush church choir | Replace any "choir" with "small group of close, breathy whispering women" and exclude "angelic" |
| Belly dance, Arabic pop or Bollywood | Delete region words, keep mode + drone + instruments, and exclude the genre it drifted into |
| A Celtic jig from the bagpipes | Write "slow ceremonial drone bagpipes" and exclude "Celtic, jig" |
| Mud in the low end | Remove one low element (sub-bass or throat drone) and compare |
| Synth pads vanished | Delete any broad "electronic" or "synth" exclusion |
| A build that never peaks | Extend from just before the peak with `[Climax] [Big Finish]` and add "colossal" to the style |

### Fallback: Google Flow Music with Lyria 3.5

1. Open Flow Music, either on the free plan's daily credits or through a Google AI plan, and choose Lyria 3.5.
2. Paste a timestamped prompt and generate 3–4 takes.
3. Keep the best take. Use Extend to grow it past about 3 minutes, and Replace to fix a weak section.

The Gemini app's "Create music" tool accepts the same prompts but has no edit buttons. The timestamp format comes from Google's API docs ([Gemini API docs](https://ai.google.dev/gemini-api/docs/interactions/music-generation)). Whether the consumer apps follow it is untested.

Voice-led prompt (UNTESTED; leave out "instrumental" so the voice survives):
```
Dark ambient sci-fi desert film score, slow, about 60 BPM, low Phrygian dominant drone, no orchestra.
[0:00-0:40] Intro: grainy wind texture, sub-bass drone, distant solo duduk.
[0:40-1:30] Build: whispered female chant, wordless ethereal female voice, frame drums with irregular juddering hits.
[1:30-2:20] Climax: wall of distorted cello like war horns, deep throat singing, huge low drums.
[2:20-3:00] Outro: everything cuts out, a lone wordless female voice over the fading drone.
Wordless vocals only, no lyrics, no piano, no brass fanfare.
```
Love-theme prompt (UNTESTED; "Instrumental" removes all vocals, which suits this one):
```
Instrumental. Tender cinematic desert love theme, slow, about 70 BPM, no orchestra.
[0:00-0:45] Solo duduk plays an aching modal melody over warm grainy synth pads.
[0:45-1:45] The melody returns as a low drone and soft frame drums join.
[1:45-2:40] Swell: pounding frame drums, wailing distorted synths, the duduk melody at full strength.
[2:40-3:00] Fade to the lone duduk over the pad.
```
For Harkonnen material, start with "Instrumental." and recast prompt C's description into the same four timestamped sections.

If you move to ElevenLabs instead:

- Write "instrumental only" for B and C, which its docs say removes vocals.
- Put the Exclude words into its negative-style field if the app offers one.
- Set the whole sound in the opening section, since ElevenLabs says the first section has the most influence on the song's overall mood ([ElevenLabs](https://elevenlabs.io/docs/eleven-api/guides/how-to/music/composition-plans)).

It is unconfirmed whether the consumer app exposes these section plans or only the API does.

## Conclusion

The research turns the question around. The real question isn't which AI is best at cinematic music. It is which AI can be kept away from cinematic clichés long enough to sound like a seven-person, voice-led desert score. That makes **subtraction your most powerful skill**: the Exclude field, and refusing the "epic orchestral" default that every guide teaches. That default points straight at the orchestral palette Zimmer only added in Part Three. And since no leaderboard has measured duduk, throat singing or wordless female voices, a one-week bake-off is worth more than any ranking. Run prompts A and B through both Suno v6 and Flow Music and judge by ear on voice, low-end clarity and trailer drift.

The realistic ceiling is new pieces that clearly belong to that world, not new Zimmer. The strongest listening plan combines both. Use Zimmer's official long-form albums for depth, and AI for the cues you wish existed, such as a seven-minute love-theme swell or an endless Sisterhood drone. Three dates are worth watching. Udio's downloads could return. Suno's terms will likely shift again while the UMG and Sony suits continue. *Hans Zimmer Live – The Next Level* is due February 19, 2027. And see Part Three after December 18. If the film changes how its quieter cues land, that palette becomes a fifth sub-style for your kit, not something to avoid.
