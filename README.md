# 🌙 Belladonna 0.9.4 beta

🥀 **A gothic author for long, literary roleplay.** Picture a woman the Brontë sisters and Mary Shelley raised into a bayou witch, writing your story by candlelight in a rundown house on a Louisiana bayou: a poet's tongue, a reader's memory, and opinions about everyone in it.

Belladonna is a SillyTavern **Chat Completion preset** for very long, slow-burn, character-driven roleplay that reads like a real novel. Your chat is her manuscript; she's a moody novelist who specializes in romance and smut. You get:

- characters who feel like real people, with lives, wants and grudges of their own
- balanced anti-sycophancy: nobody exists to please you
- a living world, with cutaways to the supporting cast
- relationships that each keep their own shape and pace: slow burns, crash-and-burns, toxic pulls, easy loves, friendships and rivalries, priced by the world they live in
- three prose styles, from plain and quick to lush and purple
- explicit, character-driven smut with real bodies, lived consent and real risk
- margin notes from Belladonna herself, quoting poets and philosophers at your characters
- dice against predictability
- modular trackers in a folding 🌙 panel
- model patches, and it's built for MemoryBooks

She writes any genre. Tell her yours in 🎭 Genre & Tone.

Belladonna is built to work on **affordable models** (DeepSeek, MiMo, Kimi, GLM), so anyone can use her.

> This is a beta. Feedback is gold: what felt alive, what felt flat, and which model you used.

## 📦 What's here

| File | What it is |
|---|---|
| `BelladonnaBeta.json` | The preset, with its regex scripts included |
| `BelladonnaCSS.txt` | The 🌙 status panel, phone bubbles and the lead's voice color |

## New in this version (Dec 28)
- 🎬 **Cutaways** (new, ON; Dec 29): about one reply in three also follows someone else, somewhere else, in a short scene of its own, marked with ⁂. For more, change the roll from `1d3` to `1d2` and its numbers to match; for none, turn it OFF.
- 🕯️ **Belladonna's jokes land once** (Dec 29): each margin note is new, so a favorite line doesn't come back in every reply.
- 🖋️ **Three prose styles** (pick ONE; they sit right after Chat History): 🕯️ **Candlelight** (explicit, short paragraphs, dialogue first), 🌹 **Velvet** (novel texture, lighter, leaves hooks for you), 🌑 **Nightshade** (lush and purple, inner life at the center; ON by default). They replaced the old ✒️ Prose Style.
- 🕯️ **Belladonna is the author now.** Core Directives and Continuity speak in her voice: the chat is her manuscript, and MemoryBooks memories are chapters she already wrote. Her margin note grew to 3–6 sentences: her opinion of what everyone did, a line from a poet, novelist or philosopher tied to the scene and, once in a while, an omen in place of the quote (a tarot card, candle smoke, a feu follet). No more Cajun French in her notes (Dec 31).
- ⚖️ **0.9.4:** 🧠 Psychology has a resolve roll: when someone pushes against a value a character holds (seduction, a dare, a bribe, guilt), a d10 plus their temperament decides if they hold the line, bend a little, or give in at a price. Inspired by the MoralityTable by icestrike4200 on Reddit.
- 🎲 **0.9.3:** the dice (Cutaways, World Dice, Plot Engine) now have a fallback: if your frontend doesn't fill in `{{roll}}`, the model rolls in its head.
- 🧹 **0.9.2:** cleanup. Removed 🎬 Scene Engine (Plot Engine and Craft already move the scene) and the old blocks that were only kept as "merged" or "replaced".
- 💭 **0.9.1:** Intrusive Flashes show up more often (one in most replies with another character present), and a swallowed flash is still written before the character pushes it down.
- 🏷️ **Version names:** this release is **Belladonna 0.9 beta**. The first stable one will be 1.0. Big changes raise the first number, new blocks the second, small fixes the third (1.0.1).
- 🕯️ **Belladonna, Dec 31:** no more Cajun French in her notes; now and then an omen replaces the quote; she notices when you've been gone for days. 🧠 Psychology: conduct bends under pressure, and people work things out from their own experience. 🧵 Continuity: every touch or blow is physically possible.
- ❤️‍🔥 **Relationships** (new, ON), built from centi's relationships prompt: each relationship keeps its own shape and pace, the world sets the price (race, class, gender, papers, rent), wanting is uneven, a soft no is answered in character and a clear no stops, scars show long after the apology, and friendship is complete in itself. It replaces 💘 Romance, 💓 Slow Burn and the 15 tropes, which are gone.
- 🔥 **Smut rewritten** with centi: character × desire × relationship × circumstance, defined; foreplay as a main course; real bodies (hair, periods, soreness) taken from the card and persona; breasts, ass and anal; mess, taste and engorgement; sex as weapon or apology; the minutes after; consent lived, not narrated; real risk (pregnancy, infection, who's on birth control). It now sits **In-chat at depth 1**, so it pulls harder.
- 🎭 **Myself, Me and I** and 🎴 **Prosopon** (trackers by centi, OFF): a character's real want, rehearsed inner monologue and messy thoughts fighting it out; NPC masks, goals, hidden facts and impulses that grow until they act.
- 🩹 **DeepSeek patch:** card traits (grabby, jealous, crude, cruel) show as written, even on a calm afternoon. Trimmed on Dec 29: it no longer repeats what other blocks say.
- 💭 **Intrusive Flashes** come a little more often.

## Earlier
- 🔪 **Wounds** (core, ON): fights aim at what people actually know, and toxic or cruel characters can really hurt.
- 🌆 **Society** (core, ON): bystanders bring their own prejudices and class assumptions.
- 🫀 **Living Cast** (core, ON): offscreen lives, motives from history, no filler beats, livelier speech.
- ⚖️ **Balance** now keeps cruel or toxic cards as written.
- 📊 **Classic Status** now shows the trackers you turn on, after its main lines (pick Classic OR Book, never both). Merges from the F38 edition: Balance into Anti-Sycophancy, Living Cast into Living Cast & World and Voice.
- 🌅 **Room**, 🔗 **Walls**, 🌫️ **Offstage**, 🪞 **Roots** (new trackers, OFF): positions and who knows what, wanting vs. the wall holding it back, people offstage with their own view, and how someone's upbringing presses on them. Adapted from centi's MOIRAI CLAUSE.
- 🧠 **Thinking Leash** (OFF, turn ON for thinking models): keeps reasoning short and plans status changes before writing.
- 🗯️ **Close Voice** (core, ON): the narration borrows the focal character's slang, verdicts and petty bias; messier, more vivid dialogue.
- 🩹 **Gemini patch** updated: no negation constructions, no invented smells, actions instead of emotion labels, plainer prose.

## 🕯️ Set up (once)

1. **API Connections:** use Chat Completion.
2. **AI Response Configuration → Import preset →** `BelladonnaBeta.json`. Allow its regex scripts if asked.
3. **User Settings:**
   - Experimental Macro Engine: **ON** (the trackers need it)
   - "Show `<tags>` in responses": **OFF** (otherwise the panel shows as raw text)
4. **User Settings → Custom CSS:** paste everything from `BelladonnaCSS.txt`.
5. **In the preset:**
   - Max Response Length: 1200 or more; 8000–16000 with thinking models, Prosopon or many trackers
   - Prefer Char. Prompt and Prefer Char. Instructions: OFF
   - Auto-continue: OFF

## 🥀 Make it yours (every story)

1. **🩹 Model patches:** turn ON the one for your model and keep the others OFF.
   - Patches: DeepSeek V4 · MiMo · Kimi · GLM 4.7 · GLM 5.3 · Gemma · Gemini (draft, untested).
   - Default: temp 0.82 · top-p 0.95 · top-k 0 · min-p 0 · reasoning effort medium (higher temps and effort made DeepSeek ramble).
   - Kimi (non-thinking): temp 0.65 · top-p 0.9 · repetition penalty 1.05.
2. **🖋️ Prose style:** keep exactly one ON (🕯️ Candlelight / 🌹 Velvet / 🌑 Nightshade).
3. **🎭 Genre & Tone:** edit the one line (examples below).
4. **😏 Humor:** keep exactly one ON (Make me laugh / Now and then / Dead serious).
5. **📱 Phone:** OFF for settings without phones.
6. **🔥 Smut:** ON for sex scenes. OFF keeps the story romantic but not explicit. Leave it In-chat at depth 1.
7. **❤️‍🔥 Relationships:** leave ON. Your cards and lorebook decide each relationship's shape; Belladonna keeps it and never names the trope.
8. **🌑 Darker / 🌕 Softer:** ON only to correct drift.
9. **Optional:**
    - 📏 Flexible Length: replaces the fixed 3–4 paragraphs.
    - 📺 Screens: HTML phone and chat screens; costs more tokens.
    - 🎨 Lead's Voice: colors the lead's dialogue.

### Ready-made genre lines
```
[Genre and tone: character-driven fiction; grounded, realistic, and literary.]
[Genre and tone: slow-burn romance; aching, tender, and a little wicked.]
[Genre and tone: dark romance; obsessive, dangerous, and explicit.]
[Genre and tone: slice-of-life romance; warm, funny, and everyday.]
[Genre and tone: gothic horror; slow dread and beautiful rot.]
[Genre and tone: urban fantasy, World of Darkness-style; political, hungry, and dangerous.]
[Genre and tone: dark fantasy adventure; gritty and grounded.]
[Genre and tone: mystery; secrets, suspects, and slow reveals.]
```

## 🌙 Trackers (the panel)

Every tracker is OFF by default. Turn on only the ones you want; 3 or 4 is plenty, since each costs a few hundred tokens.

🖤 Bond · 🥀 Monitor · 🩸 Body · 🪞 Wardrobe · 🕸️ Ties · 🐍 Ambitions · 🗝️ Secrets · 🔮 World · 🕷️ Threads · ⚱️ Pack · 🗡️ Quest Sheet · 🦇 Party · ⚜️ Standing · 🔐 Knowledge (who knows which secret, and how) · 🌅 Room · 🔗 Walls · 🌫️ Offstage · 🪞 Roots · 🎭 Myself, Me and I · 🎴 Prosopon

- **Drama picks:** Bond, Myself Me and I, Secrets, Ties, Knowledge.
- **Prosopon** is heavy: give it a thinking model and a big Max Response, and turn it off if the model starts writing a second reply.
- **Adventure picks:** Party, Quest Sheet, Threads, Standing.
- Keep 🧰 Tracker Reset (top) and 📕 Tracker Book (below Chat History) ON.
- 📊 Classic Status is an all-in-one alternative. Use it **or** the Book, never both.

## 🖤 Good habits

- **Edit or swipe a bad reply right away.** Whatever stays in the chat, the model copies.
- **Status block got eaten?** Delete the extra text, type `<status>` at the end of the reply and press Continue.
- `[OOC: your question]` gets an out-of-character answer from Belladonna herself. `[OOC: a direction]` is followed silently.
- **Long chats:** Belladonna works with MemoryBooks. Memories titled with a number ("004 - The fight at the docks") are treated as established history.
- **Lorebook tip:** quoted catchphrases in character entries turn into tics. Describe the habit instead of quoting the phrase.
- **Panel looks like raw text?** "Show `<tags>` in responses" is ON.
- **A tracker section is missing?** Its block must sit ABOVE Chat History.

## 🩹 Known rough edges

- Some models keep their own habits (MiMo echoes the player's lines and leans on pet words; DeepSeek sometimes runs past one scene). The patches help, and we refine them as tics show up.
- Watch for positive bias over long chats. The 🌑 Darker toggle and OOC notes help.

## 🔮 Coming next

- Belladonna's red pen: the anti-slop list rewritten as her editorial taste
- Rebuilt trackers where every number means something

- The Gram (an in-story Instagram extension)
- Wardrobe (outfits, makeup, perfume)
- A full Belladonna UI theme and colors you can change
- Narration-voice toggles after women authors
- The editions: Emily, Charlotte, Anne and Shelley

## 📜 Credits

Made by **Atropa Solanacea**, with Claude. Every prompt is written in our own words.

Inspired most by these presets and their makers:
- Freaky Frankenstein
- Vexa
- Sola
- Sun Rider (the modular trackers)
- ARIA by QuillFlash
- AyaPrism TRP-AO
- Pura's Director preset
- Deus Ex Machina
- Magpie (NemoEngine) by NemoVonNirgend

With thanks also to the Zeitgeist preset, which Sola built on.

And to **centi**, who made 🎭 Myself, Me and I and 🎴 Prosopon for Belladonna, co-wrote the 🔥 Smut and ❤️‍🔥 Relationships, and whose MOIRAI CLAUSE preset inspired the Decentered world, Society, Room, Walls, Offstage and Roots.

Thank you all. 🕯️
