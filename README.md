# The Appliers Practical: Saltbush Print

**Spend 2 to 3 hours, including a recording of about 5 minutes.** Wrap up at three hours. Aim for one small working flow you can explain. Loose ends are fine. Tell us roughly how long you spent.

This exercise is a small version of what we do with every client. We sit with a business and learn how it runs today (Discover). We decide with them what to keep and what to change (Optimise). Then we put working software in front of the people who will use it, quickly, and let them tell us what is wrong with it (Apply).

You are joining at the end of Discover. The sessions have been recorded, the client has sent their data, and it is your turn to decide what to build, build a small first version, and play it back to the client.

## The client

Saltbush Print is a fictional commercial print studio with about a dozen staff. The owner, Jo, rang us after 600 menus went out with the wrong price on them. She wants help before the Christmas rush.

Everything we have is in [`client/`](client/README.md):

- **Five discovery transcripts**, about 4 hours 40 minutes of conversation with the owner, the front office, the production floor, sales and accounts. They are raw automatic transcripts, about 35,000 words in all.
- **The client's answers** to our systems and tools questionnaire.
- **Documents they gave us**: a press list after everyone had written on it, a job docket, their written procedure and the bookkeeper's reprints ledger.
- **A snapshot of one real afternoon**: exports from their spreadsheet, their job system, the shared proofs mailbox and the press folders.

Start with [`client/README.md`](client/README.md).

## What we are asking you to do

1. **Work out what is going on.** Use the transcripts and the data to understand how a job moves through Saltbush Print, where it goes wrong, and what the people who work there need. They do not all agree with each other.
2. **Decide what goes in version one.** Pick one part of Friday’s print handover where you can make a difference for someone at Saltbush Print. Explain why you chose it, what you’d leave for later, and how you’d handle any open decisions.
3. **Build a first version** using the snapshot data. Someone at Saltbush Print should be able to take an action in it, and someone else should see the result.
4. **Take the late call.** Once your first version works, open [`follow-up/late-call.md`](follow-up/late-call.md) and change your product in response. Spend about 20 minutes on it. How the news gets into your product, and who enters it, is yours to decide. If you saw it coming and your first version already copes with some of it, that is a good sign: show us, and say what tipped you off.
5. **Record a playback** for the client and send us your work.

The client told us several things that must not change. They are in the transcripts and the questionnaire. We expect your design to respect them, or to say clearly why it does not.

Treat Thursday 12 November 2026 at 3:00 pm as the starting point. When a rule is still open, show how your product surfaces the question and say who you’d ask.

## Using AI

**Use AI. We do.** We’ve allowed for AI in the three-hour timebox. Use the tools you like to work through the transcripts, build the prototype and check your work. Start with the material in `client/`, then bring in the late call once your first version works.

- **Check what the client said.** If an AI summary shaped a decision, check it against the original material and note the timestamp or record. People remember things differently, and those details can change what you build.
- **Build something you can walk us through.** We’ll open the code with you in the interview and ask how it’s organised, where the workflow decisions happen and why you built it that way. Keep it easy for another engineer to pick up.
- **Choose a stack you’re comfortable with.** A common, well-supported language or framework is a good fit. Tell us what you chose and why.
- **Tell us how you used AI.** In your notes, say which tools helped and what you used them for. Give one example of an output you verified, corrected or set aside, and what you did next.

## What to keep small

- A local demo is enough. No hosting, no sign-in system, no real email or file integrations. Loading the snapshot files is fine.
- It needs to run from a fresh clone in a few commands, which you list in your notes.
- Visual polish is not the point. Clear beats pretty.
- You do not need a full test suite. One automated check on the rule you think is riskiest is worth more than ten on the easy parts.

## What a good three hours looks like

- One flow that works end to end on Friday's list: someone records or decides something, and someone else sees the result.
- A clear, evidence-backed decision for the jobs in your chosen flow, with any unresolved cases visible.
- One automated check on the rule you think is riskiest.
- Notes where each section is a few honest lines.
- A single-take recording.

You will see more that you could build. Write it down under "What comes next" and stop.

## Suggested use of your time

| About | On |
| --- | --- |
| 40 min | Digesting the transcripts and data, and deciding what goes in version one |
| 75 min | Building the first version |
| 20 min | The late call |
| 30 min | Notes and recording |

## What to send us

1. **Your code**, as a private repository link or a zip. Work in your own copy of this repo.
2. **A screen recording of about 5 minutes, with your voice.** One take is fine. Talk to Jo and her team as if they were on the call. Use your product on screen with their real jobs. Show them a job that can go ahead and one where somebody has to act. Tell them what you are keeping the same and what you are changing. Show what the late call changed. Finish by asking them one question whose answer would change what you build next. Any screen recorder is fine, your camera is optional, and you can send a link or a file.
3. **`NOTES.md`**, with a few lines for each section of [`NOTES-TEMPLATE.md`](NOTES-TEMPLATE.md).

Send these to your hiring contact. Please keep your copy private and do not publish it.

## How we assess it

| We look at | What good looks like |
| --- | --- |
| Reading the client | You found what matters in a lot of noise, noticed where people disagree, and can point to where each claim comes from. |
| Scoping | Your first version is small, useful to a named person, and respects what the client said must stay. You can say what it is worth using figures the client could check, and what you left out and why. |
| Working software | A reviewer can run it, take an action and see the result change for someone else. The result follows the supplied evidence and makes open decisions visible. |
| Code and tools | Another engineer can follow the code, and you can explain the choices that shape the workflow. |
| Handling change | The late call changed your product in a sensible, small way. |
| Playback | Jo's team would recognise their own day in your recording and would know what you need from them next. You handle what people told us with the care you would on a real engagement. |

Whatever role you are applying for, we expect something that runs. For engineering roles we weight the code more heavily. For consulting and product roles we weight the reading, scoping and playback more heavily, and one screen over the snapshot data with one real action is enough.

## What happens next

We will run your submission and watch your recording before we meet. The interview is about 45 minutes. You will walk us through your code, we will ask where some of your decisions came from, and then we will change something about the client's situation and ask how you would handle it. There is nothing to prepare beyond knowing your own work.

If something in the brief is unclear, or you need an adjustment to the format or timing, ask your hiring contact. If something about the client is unclear, do what you would do on a real engagement: make a call, write down the assumption, and note the question you would ask them.
