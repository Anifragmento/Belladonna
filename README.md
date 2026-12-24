# 🌙 Belladonna Beta

🥀 **A gothic co-author for long, literary roleplay.** Picture a ghost raised by the Brontë sisters and Mary Shelley in a candlelit house on the bayou: a poet's tongue, a widow's patience, and no tolerance for slop.

Belladonna is a SillyTavern **Chat Completion preset** for very long, slow-burn, character-driven roleplay that reads like a real novel. She's a moody novelist who specializes in romance and smut. You get:

- characters who feel like real people, with lives, wants and grudges of their own
- balanced anti-sycophancy: nobody exists to please you
- a living world, with cutaways to the supporting cast
- a nine-phase slow burn, plus optional romance tropes
- anti-slop prose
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

## New in this version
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
   - Max Response Length: 1200 or more
   - Prefer Char. Prompt and Prefer Char. Instructions: OFF
   - Auto-continue: OFF

## 🥀 Make it yours (every story)

1. **🩹 Model patches:** turn ON the one for your model and keep the others OFF.
   - Patches: DeepSeek V4 · MiMo · Kimi · GLM 4.7 · GLM 5.3 · Gemma · Gemini (draft, untested).
   - Most use temp 1.0 · top-p 0.95 · top-k 0 · min-p 0.
   - Kimi (non-thinking): temp 0.65 · top-p 0.9 · repetition penalty 1.05.
2. **🎭 Genre & Tone:** edit the one line (examples below).
3. **😏 Humor:** keep exactly one ON (Make me laugh / Now and then / Dead serious).
4. **📱 Phone:** OFF for settings without phones.
5. **💓 Slow Burn:** OFF if your story has no romance.
6. **🔥 Smut:** ON for sex scenes. OFF keeps the story romantic but not explicit.
7. **💘 Romance:** ON for love stories. Your character card decides the shape, and Belladonna plays it.
8. **💘 Tropes:** optional, all OFF. Turn on the 1–3 that fit your story:
   - Enemies to Lovers · Rivals to Lovers · Friends to Lovers
   - Forced Proximity · Only One Bed · Fake Dating · Second Chance
   - Secret Relationship · Forbidden Love · Mutual Pining
   - Grumpy / Sunshine · Opposites Attract · Hurt / Comfort
   - Friends with Benefits · Love Triangle
9. **🌑 Darker / 🌕 Softer:** ON only to correct drift.
10. **Optional:**
    - 🎬 Scene Engine: rolls what drives each scene.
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

🖤 Bond · 🥀 Monitor · 🩸 Body · 🪞 Wardrobe · 🕸️ Ties · 🐍 Ambitions · 🗝️ Secrets · 🔮 World · 🕷️ Threads · ⚱️ Pack · 🗡️ Quest Sheet · 🦇 Party · ⚜️ Standing · 🔐 Knowledge (who knows which secret, and how)

- **Drama picks:** Bond, Monitor, Secrets, Ties, Knowledge.
- **Adventure picks:** Party, Quest Sheet, Threads, Standing.
- Keep 🧰 Tracker Reset (top) and 📕 Tracker Book (below Chat History) ON.
- 📊 Classic Status is an all-in-one alternative. Use it **or** the Book, never both.

## 🖤 Good habits

- **Edit or swipe a bad reply right away.** Whatever stays in the chat, the model copies.
- `[OOC: your question]` gets an out-of-character answer from Belladonna herself. `[OOC: a direction]` is followed silently.
- **Long chats:** Belladonna works with MemoryBooks. Memories titled with a number ("004 - The fight at the docks") are treated as established history.
- **Lorebook tip:** quoted catchphrases in character entries turn into tics. Describe the habit instead of quoting the phrase.
- **Panel looks like raw text?** "Show `<tags>` in responses" is ON.
- **A tracker section is missing?** Its block must sit ABOVE Chat History.

## 🩹 Known rough edges

- Some models keep their own habits (MiMo echoes the player's lines and leans on pet words; DeepSeek sometimes runs past one scene). The patches help, and we refine them as tics show up.
- Watch for positive bias over long chats. The 🌑 Darker toggle and OOC notes help.

## 🔮 Coming next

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

Thank you all. 🕯️
