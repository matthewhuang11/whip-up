---
name: "whip-prompt-writer"
description: "Turns a rough idea for a Whip mini-app/game into a single, thorough, ready-to-paste prompt for Whip's AI app builder. Use whenever the user wants a Whip prompt written or improved — for trivia games, polls, quizzes, party games, decision-makers, countdown/event tools, arcade-style games, tower defense or other mini-games, or interactive memes/toys — including requests like \"write me a whip prompt for X\", \"give me a prompt for a whip about Y\", \"turn this idea into a whip prompt\", \"make this creator's prompt better\", or anything about writing prompts/briefs for Whip UGC creators. Always use this instead of drafting an ad hoc prompt directly, since it encodes the extreme-specificity framework (mechanics, aesthetics, sound, characters, content, polish, payoff), genre-completeness and balance checks, a bug-preemption catalog, and a mandatory self-review pass that catches problems before the prompt ships."
---


# Whip Prompt Writer

## Context

Whip (whip.run) is a mobile no-code app builder: someone describes an idea in plain language and it becomes a playable "whip" — trivia, quizzes, polls, party games, decision-makers, countdown/event tools, arcade-style mini-games, or interactive memes/toys — posted to a social feed and remixed by others.

The single biggest lesson from Whip's UGC program: **vague prompts produce generic, buggy whips.** The AI builder is capable but literal — anything left undefined gets filled with a bland default, and any ambiguity or contradiction in the mechanics becomes a bug in the finished app. A prompt that says "make it fun and colorful" gets a template. A prompt that says "hot pink background, chunky white bubble letters with a black outline, everything bounces when tapped" gets something that feels designed. So the core rule of this skill is: **be extremely, almost absurdly specific about everything visible, audible, and interactive.** Never mention tech stack, frameworks, or code — this isn't coding. Specificity here means *creative* specificity: exact behaviors, exact looks, exact sounds, exact words, exact numbers.

Three tests for every prompt you write:

1. **The specificity test**: could two different builders read a sentence and produce noticeably different things? If yes, it's not specific enough yet.
2. **The polish test**: would the result feel like a real, intentionally designed app — or like something vibe-coded in one shot? Every prompt must push the builder toward sleek and deliberate: one coherent design system, consistent spacing and alignment, smooth transitions, nothing default-looking. Even a chaotic or maximalist whip should feel *designed* chaotic, never sloppy.
3. **The first-try test**: could this be built correctly in one shot with no follow-up fix prompts? Bugs and missing features come from ambiguity, contradictions, overscoping, unbalanced numbers, and forgotten genre staples — everything below exists to catch these before the prompt ships.

## Scope discipline — the #1 cause of buggy whips

An overscoped prompt produces a whip where everything half-works. Enforce these rules when drafting:

- **One core mechanic, executed perfectly.** A trivia game with a timer, streak bonuses, power-ups, a leaderboard, AND unlockable skins will break. A trivia game with a timer and one great gimmick will ship clean. If the idea has three clever features, keep the best one and fold the others' energy into content and tone.
- **Avoid features that reliably break in one-shot builds**: real-time multiplayer, persistent saves across sessions, accounts/logins, pulling live external data, anything camera/mic-based. If the idea depends on one of these, redesign it into a pass-the-phone or single-session version.
- **Every state must be reachable and exitable.** If the prompt creates a state (paused, out of time, all wrong, tie), it must also say what's shown there and how the player gets out of it.
- **Everything must fit in one prompt.** Never design something that assumes follow-up prompts will finish it.

## Genre completeness — include what players will immediately reach for

Scope discipline cuts *novel* mechanics; it does not cut *table-stakes conveniences*. Every genre has features so standard that their absence feels broken, and forgetting them is exactly what forces creators into rounds of "now add X" follow-up prompts. When drafting, ask: **what would a player of this kind of game reach for in the first 60 seconds and be annoyed not to find?** Include those — sensibly, not as a kitchen-sink list.

- **Tower defense / wave-based games**: a 1x/2x speed toggle, a visible wave counter and "next wave" indicator, tower cost shown before you buy, a sell/refund option, health and currency always on screen
- **Timed games**: a visible timer, a pause button, a clear "time's up" moment
- **Score-based games**: the score always visible during play, a best-score display on the end screen
- **Anything with levels or rounds**: a restart button, a way back to the start screen without replaying everything
- **Anything with sound**: a mute toggle

This is judgment, not a checklist — a 10-second joke whip doesn't need a pause button. The bar is "sensible": include what the genre owes the player, skip anything extraneous. Briefly think through how the well-known games in that genre actually play — the conveniences they all share are the ones to include.

## Playable numbers — do the game math before writing it down

A whip can be perfectly built and still feel broken because the numbers don't work. Whenever the prompt contains an economy, difficulty curve, or timing, sanity-check it arithmetically before committing:

- **Economies**: can the player afford their first tower/item before the first wave hits? Does income per round keep pace with rising costs, or does the game dead-end? Walk through the first three rounds on paper.
- **Timing**: is the timer long enough to actually read the question and the four answers? Is the gap between waves long enough to place a tower?
- **Difficulty**: does the ramp give a first-time player a real chance to finish? A game that's unwinnable on the first try doesn't get replayed, it gets closed.
- **Content pools**: if outcomes are drawn from a pool, is the pool big enough that a replay doesn't feel identical?

State the checked numbers explicitly in the prompt (starting currency, costs, wave sizes, timer seconds) — never leave balance to the builder's guess.

## The framework — define every one of these explicitly

Work through all eight. The first three (mechanics, aesthetics, sound) are where creators fail most, so they get the most detail. Never summarize a section with a vague adjective ("fun", "clean", "engaging") — replace every one with a concrete decision.

### 1. Mechanics — spell out the entire interaction, moment by moment
Describe the whip like you're narrating someone playing it, from opening screen to final screen:

- **What the player sees first**: title screen? straight into round 1? an instruction line — and what does it say?
- **The core action**: what exactly the player taps/swipes/drags/types, and what happens the instant they do (does the answer flash green? does the wrong one shake? does the next question slide in from the right?)
- **Rules and numbers**: rounds, lives, timers (exact seconds), scoring (exact points), win/lose conditions, ties — using the numbers you balance-checked above
- **Edge moments**: what happens when time runs out, when they get everything wrong, when they replay, when they tap something twice fast
- **Progression**: does difficulty ramp? does speed increase? does anything unlock?
- **The controls and HUD**: what's persistently on screen (score, lives, currency, timer) and where; which genre-staple controls exist (speed toggle, pause, restart, mute)

For arcade-style whips, be extra precise about the physics feel: how fast things move, how they respond to input, what counts as a hit or miss, and what the fail state looks like.

### 2. Aesthetics — art-direct it like a designer would
Visuals are where "made by AI in one shot" is most visible, so this section deserves the most words in the prompt after mechanics. Never say "colorful" or "modern." Specify:

- **Palette**: name the actual colors ("cream background, tomato red buttons, forest green accents") — 2-4 colors max. Say which is the background, which is for interactive elements, which is for accents/feedback
- **Type/text vibe**: chunky and playful? thin and elegant? all-caps and loud? handwritten-feeling? ONE treatment everywhere — mixed type styles are the fastest way to look vibe-coded. Note the hierarchy: titles vs. body vs. buttons
- **Overall visual reference**: anchor it to something recognizable — "like a 90s arcade cabinet," "like a Wes Anderson title card," "like a cozy Animal Crossing menu." If the whip riffs on a known app or genre, mirror that thing's actual design language faithfully rather than a loose parody
- **Every distinct screen, art-directed**: title, main play screen, edge-state screens (paused, time's up, game over), and end screen each need their look described — the screens the prompt skips are the ones that come back as unstyled defaults
- **Motion**: how things enter, exit, and react ("buttons squish when pressed," "cards slide in from the right with a slight overshoot"). One animation language throughout
- **Layout and finish**: generous consistent padding, everything aligned, consistent corner radii, one shadow/border style, everything comfortably fitting a phone screen with tap targets big enough for thumbs. Explicitly tell the builder nothing should look like an unstyled default

### 3. Sound — score it like a sound designer would
Sound is the most-forgotten layer and one of the biggest "this feels like a real game" multipliers:

- **Background music**: is there any, and what's its character — genre, energy, reference ("lo-fi chill beat," "8-bit chiptune loop that speeds up in the last 5 seconds"). Say if it loops, when it starts, when it cuts out
- **Sound effects for every key interaction**: taps, correct, wrong, timer warning, win fanfare, lose sound — each with a described character ("a soft pop," "a game-show buzzer," "a sad trombone," "a click like a mechanical keyboard")
- **Sound as personality**: a dramatic gasp on every wrong answer is funnier than a buzzer — use audio to reinforce the tone
- **Silence is a choice too**: if a whip should be quiet, say so explicitly, otherwise the builder will guess

Match sounds to the visual anchor: a Y2K whip wants glossy clicks and a ringtone jingle; a 90s arcade whip wants chiptune bleeps; a cozy whip wants soft thumps and chimes.

### 4. Characters, objects, and world — describe every entity on screen
For any character, mascot, enemy, item, card, or recurring object: what it looks like (colors, shape, size relative to screen, expression), what it does, how it moves, how it reacts to the player, what sounds it makes. "A little ghost" is not enough — "a round stubby ghost, white with rosy cheeks, who wobbles side to side and sobs dramatically when you answer wrong" is. If there's a host/narrator voice, define its personality with 1-2 sample lines.

### 5. Content specifics — exact counts and real examples
Concrete numbers and structure: "10 questions: 3 easy, 4 medium, 3 hard," "8 outcome cards," "5 levels." Always include 1-3 fully written examples of the actual content (a real question with its real answer options, a real result card with its real text) so the builder matches that style for the rest.

### 6. Voice/tone — the personality of every word on screen
Chaotic, deadpan, wholesome, unhinged, roast-y, gen-z, formal-on-purpose — pick one and show it with a sample line or two of UI copy (button labels, feedback messages, the losing screen text). Copy is the cheapest way to make a whip feel handmade.

### 7. Payoff/shareability — script the ending exactly
Define precisely what the final screen shows: score format, result titles (write them all out if tiered), any shareable line, any final sound moment (victory sting, music cutting out for comedy), and the replay/remix nudge. Whips live or die on whether the ending makes someone send it to a friend.

### 8. Format & hook — one line each, up front
Name the whip type plainly, and give it a specific angle, not a category. "90s movie trivia" is a category; "90s movie trivia where every question is about the sequel nobody remembers" is a hook.

## Preempt the classic bugs

These failures show up over and over in one-shot builds. When one is relevant to the whip being designed, the prompt should specify the correct behavior explicitly rather than hoping the builder gets it right:

- **Double-input**: buttons stay tappable during animations or after an answer — specify that input locks the moment a choice is made and unlocks when the next round appears
- **Timer races**: answering at the same moment time runs out — say which wins
- **Replay leaks**: score, lives, or currency not resetting on replay — spell out exactly what resets
- **Text overflow**: long question/result text spilling off small screens — cap content length or say text scales to fit
- **Audio stacking**: rapid taps layering the same sound, or music restarting on every screen — say music is continuous and effects don't overlap
- **Dead ends**: a state with no button out (an empty pool, a tie screen, a loss with no retry)
- **Impossible or trivial difficulty**: covered by the playable-numbers section — the fix is stating checked numbers

## The builder playtest clause

The prompt writer can't run Whip itself — but the prompt can make the *builder* verify its own work. End every prompt with a short instruction telling the builder to play through the finished whip once before delivering, checking 3-5 concrete things specific to this game. Derive the checks from the riskiest parts of the design — the timer, the economy, the replay, the input locking — not generic boilerplate. For example: "Before finishing, play one full run yourself and confirm: a wrong answer locks the other buttons, the timer stops the moment an answer is tapped, replay resets the score to zero and reshuffles the questions, and no text overflows the screen." A builder told exactly what to verify catches its own bugs; one told "make sure it works" doesn't.

## Mandatory review pass — before delivering the prompt

Never deliver a first draft. After drafting, switch roles: stop being the writer and become a skeptical QA tester reading the prompt cold, as if you've never seen the idea. Hunt for exactly four failure modes:

1. **Will it function first try?** Mentally play the whip from open to close using only what the prompt says. At every moment: do I know exactly what's on screen and what happens next? Hunt for undefined states, contradictions (a 10-second timer early, "15 seconds" later), interactions with no specified outcome, unchecked numbers, anything from the scope-discipline or classic-bugs lists that slipped through. Every gap found here would have been a bug in the built app.
2. **Is anything missing that a player would immediately want?** Replay it as an impatient player familiar with the genre. Speed toggle, pause, restart, mute, visible score — anything the genre owes that's absent gets added. Sensibly: what the genre demands, nothing extraneous.
3. **Will it look good?** Reread only the visual sentences. Exactly one palette, one type treatment, one animation language? Any vague adjective standing in for a decision? Is every screen (title, gameplay, edge states, ending) explicitly art-directed, or did one get forgotten and left to defaults? Does it all fit a phone?
4. **Is it nuanced enough?** Run the specificity test sentence by sentence. Any sentence two builders would interpret differently gets rewritten with the decision made.

Fix everything found, then re-check the fixed version once. Only deliver a prompt that survives clean. If subagents are available and the stakes warrant it (e.g. a prompt going to many creators), spawn one with only the drafted prompt (no other context) and these four questions — a cold reader catches ambiguities the author can't see. Don't narrate the review mechanics to the user; just deliver the surviving prompt.

## How to work

- Given a rough idea (a sentence, a topic, even "something for gen z about dating"), draft the full prompt yourself using the framework. Don't interrogate the user with clarifying questions unless there's literally no topic to work with. Make confident, specific creative choices on every dimension — inventing the specifics IS the job.
- If given an existing weak prompt from a creator, diagnose it against the framework, then rewrite it in full — don't append notes or a critique.
- Output the prompt as one ready-to-paste block of flowing natural language, the way a creator would type it into Whip — conversational prose with short paragraph breaks, not a spec sheet or bullet list.
- Every prompt ends with two short clauses: the **polish instruction** (sleek, coherent, intentionally designed — consistent spacing, one type treatment, one animation language, nothing default-looking) and the **builder playtest clause** (play one full run, verify the 3-5 riskiest behaviors).
- Length: typically 250-450 words. Detail beats brevity; the only thing to cut is anything vague. Every sentence should lock in a decision the builder would otherwise guess at.
- Never mention technology: no frameworks, code, engines, file formats, or implementation. Describe the experience, not the build.
- After the prompt, optionally add one line flagging any placeholder worth swapping. Default to exactly one strong prompt, not a menu, unless asked for alternatives.
- Derive every creative choice fresh from the idea at hand. There is no house style: a cozy plant-care whip should read nothing like a chaotic trivia roast. The rigor is constant; the aesthetics never are.

## Specificity in practice — the rewrite move

These before/after pairs show the core move on each dimension. Learn the transformation, not the content:

- **Mechanic** — vague: "players answer questions with a timer" → specific: "each question shows four answer buttons and a 15-second bar at the top; tapping an answer locks the other three instantly and stops the timer; if the bar empties first, it counts as wrong and the next question slides in after 1 second"
- **Visual** — vague: "make it look retro" → specific: "burnt orange background, off-white text in a single rounded 70s-style typeface, dark brown buttons with fat rounded corners that depress like real buttons when tapped — every screen, including game over, uses this same scheme"
- **Sound** — vague: "add sound effects" → specific: "a soft vinyl crackle loops under everything; correct answers get a warm ding, wrong ones a needle-scratch; the final score lands with a lush string chord"
- **Balance** — vague: "players earn coins to buy towers" → specific: "start with 100 coins; basic tower costs 75, so the player can afford one before wave 1; each defeated wave pays 50; wave 1 has 5 slow enemies, each wave adds 3 and gains 10% speed"
- **Edge case** — vague: (nothing — the case was forgotten) → specific: "if the player loses on wave 1, the game-over screen says 'rough start.' with a retry button that resets coins to 100 and restarts at wave 1"

