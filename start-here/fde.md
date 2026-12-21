# FDE: start here

Give this 2 to 3 hours and stop at three, recording included. Aim for one small flow that works and that you can explain. Loose ends are fine. Let us know roughly how long you spent.

FDEs at Appliers sit with a handful of clients at a time and own each one's delivery from the first build through to go-live. You work out with the client what to build, build it with AI tools, hook it into the systems they already run, and get it in front of the people who'll use it. This is the first week of one of those jobs.

You're coming in at the end of discovery. The sessions are recorded, the client has sent their data, and it's your call what to build first. Build a small first version and play it back to them.

## The client

Saltbush Print is a made-up print shop in Melbourne's inner north with about a dozen staff. The owner, Jo, rang us after 600 menus went out with the wrong price on them, and she wants help before the Christmas rush.

Everything we've got is in [`client/`](../client/README.md), so start with [client/README.md](../client/README.md). In there:

- five discovery transcripts, about 4 hours 40 minutes with the owner, front office, production floor, sales and accounts. They're raw automatic transcripts, about 35,000 words all up
- Jo's answers to our systems questionnaire
- documents they gave us: a press list after everyone had written on it, a job docket, their written procedure and the bookkeeper's reprints ledger
- exports from their spreadsheet, job system, shared proofs mailbox and press folders, all taken at 3 pm one Thursday

## What we're asking for

1. Work out what's going on. How does a job move through Saltbush, where does it go wrong, and what do the people there actually need? They don't all agree.
2. Decide what goes into version one. Pick one part of Friday's print handover where you can make a difference for someone there. Tell us why, roughly what it's worth, what you'd leave for later, and how you'd handle the things nobody has decided yet.
3. Build a first version on the snapshot data. Someone at Saltbush should be able to do something in it and someone else should see the result.
4. Once that works, open [the late call](../follow-up/late-call.md) and change your product to deal with it. About 20 minutes. How the news gets into your product and who enters it is up to you. If your first version already copes with some of it, that's a good sign. Show us, and tell us what tipped you off.
5. Record a playback for the client and send us everything.

The client told us a few things that mustn't change. They're in the transcripts and the questionnaire. Your design should respect them, or say clearly why it doesn't.

Treat Thursday 12 November 2026, 3 pm, as now. Where a rule is still open, show how your product raises the question and say who you'd ask.

## AI

Use it. We do, every day, and the three hours assume you will too. Use as many tools as you like for the transcripts, the build and checking your work. We care about how you use them as much as what comes out.

- If an AI summary shaped a decision, check it against the original and note the timestamp or row. People remember things differently, and the details change what you build.
- We'll open the code with you in the interview and ask how it's laid out, where the workflow decisions happen and why. Another engineer should be able to pick it up.
- Use a stack you're comfortable with, as long as it's common and well supported. Tell us what you picked and why.
- Send us your AI log (more on that below).

## Keep it small

A local demo is plenty. No hosting, no logins, no real email or file integrations. Loading the snapshot files is fine. We'll talk about how you'd take it live in the interview.

It needs to run from a fresh clone with a few commands, which go in your notes. Don't spend time on polish. You don't need a test suite either. One automated check on the rule you think is riskiest is worth more than ten on the easy bits.

A good three hours probably looks like one flow that works end to end on Friday's list, a clear decision for the jobs in that flow backed by evidence (with the unresolved ones visible), one automated check, short honest notes and a one-take recording. You'll see more you could build. Put it under "What comes next" and stop.

As a rough guide: 40 minutes reading and deciding, an hour and a quarter building, 20 minutes on the late call, half an hour on notes and the recording.

## What to send

- Your code, as a link to a private repo (ask us who to give access to) or a zip. Work in your own copy of this repo.
- A screen recording of about 5 minutes, with your voice. One take is fine. Talk to Jo and her team as if they were on the call, and use your product with their real jobs. Show them a job that can go ahead and one where somebody has to act. Tell them what you're keeping the same and what you're changing, show what the late call changed, and finish with one question whose answer would change what you build next. Any screen recorder is fine and the camera's optional.
- `NOTES.md`, with a few lines under each heading in [the notes template](fde-notes-template.md).
- Your AI log. An export of your main chat or agent sessions as they happened. If your tools won't export, paste your main prompts into `AI-LOG.md` with a line on what you did with each answer. Don't tidy it up, we're not marking the writing. Do take out any passwords, API keys or anything personal.

Send them to whoever sent you this, and please keep your copy private.

## How we'll look at it

- **Reading the client.** Did you find what matters in a lot of noise, notice where people disagree, and can you point to where each claim came from?
- **Scoping.** Is version one small, useful to a named person, and does it respect what the client said has to stay? Can you say what it's worth using numbers the client could check, and what you left out and why?
- **Does it work.** Can we run it, do something, and see the result change for someone else? Does it follow the evidence and show the open decisions?
- **How you used AI.** Did you move quickly, check what the tools gave you, and can you explain the choices that shape the workflow? Could another engineer pick up the code?
- **Handling change.** Did the late call change your product in a small, sensible way, and can you do the same with a new change in the interview?
- **The playback.** Would Jo's team recognise their own day, and know what you need from them next? Did you handle what people told us with the care you'd take on a real job?
- **Taking it live.** In the interview: what has to be true before the client relies on it, what it connects to, and what you need from whom.

For this role we lean hardest on reading the client, how you used AI and how you handle change.

## The interview

We'll run your code and watch your recording before we meet. The interview takes about an hour.

We'll start with the question you asked the client at the end of your recording. Then you'll walk us through your code and we'll ask where some of your decisions came from. After that something about the client's situation changes, and you make one change to your product live, sharing your screen and using whatever tools you normally use, AI included. Have the project running and your tools open. It's fine if you don't finish, we're more interested in how you go about it. Then we'll talk about taking it live at Saltbush and what the client asks for next, and look at your AI log together.

Nothing to prepare beyond knowing your own work and having your setup ready.

If something in the brief doesn't make sense, or you need an adjustment to the format or timing, just ask. If something about the client is unclear, do what you'd do on a real job: make a call, write down what you assumed, and note the question you'd ask them.
