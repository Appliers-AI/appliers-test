# Associate FDE: start here

Give this 2 to 3 hours and stop at three, recording included. Let us know roughly how long you spent. Something small that works and that you can explain will do better than something big you can't.

Associates at Appliers work on live client jobs with a senior engineer. You'd be in the client sessions, building with AI tools, and changing things when the client tells you what's wrong. This is one afternoon of that.

## The client

Saltbush Print is a made-up print shop in Melbourne's inner north with about a dozen staff. The owner, Jo, rang us after 600 menus went out with the wrong price on them, and she wants help before the Christmas rush.

Everything we've got is in [`client/`](../client/README.md), so start with [client/README.md](../client/README.md). There are five discovery transcripts (about 35,000 words, straight from the recorder and not cleaned up), Jo's answers to our systems questionnaire, some documents they gave us, and exports from their systems taken at 3 pm on a Thursday.

That's a lot to read, and we don't expect you to read every word in three hours. Put your time into sessions 1 to 3, which cover how jobs get approved and what happens at the press. Sessions 4 and 5 are mostly quoting and accounts, so skim or search those. AI is a good way to find your way around all of it, just check the bits you rely on.

## Your brief

Nadia runs the engagement. She's done the discovery sessions and agreed with the client what gets built first. This is the note she left you:

> Hi, welcome aboard.
>
> We've agreed with Jo's team that the first thing we build is Mel's press list for Friday. Mel runs the press. She starts at 6 am on her own and works off a paper list clipped next to the big press. For every job on it she needs to know whether she can print it, and if so how many and from which file. If she can't, she needs to know what she's waiting on and who's got it.
>
> At the moment that list comes out of the office spreadsheet plus whatever people write on it in biro. Can you build a first version off the Thursday 3 pm snapshot? Someone in the office should be able to record or decide something, and Mel's list should pick it up.
>
> I haven't gone through the jobs one by one yet, and that's where the real work is. What counts as a "yes" at Saltbush is in the transcripts, and the staff don't all agree on it. If Jo hasn't made a call on something yet, don't make it for her. Show the question and who'd answer it.
>
> There are a few things they've said can't change. They're in the sessions and in Jo's questionnaire.
>
> Nadia

Treat Thursday 12 November 2026, 3 pm, as now.

## What to do

1. Go through the transcripts and the snapshot and work out what Mel should see at 6 am for each job on Friday's list, and why. Note where each answer came from.
2. Build a first version over the snapshot data. Someone in the office does something, and Mel's list changes.
3. Once that works, open [the late call](../follow-up/late-call.md) and change your product to deal with it. About 20 minutes.
4. Record about 3 minutes showing it to Tess, who runs the front office, and Mel. Show them Friday's list, one job Mel can run and one she can't, and the late call before and after. Finish with one question you'd want to ask them.
5. Send it all to us.

## AI

Use it. We do, every day, and the three hours assume you will too. Use as many tools as you like for reading the transcripts, writing the code and checking your work. We care about how you use them as much as what comes out.

A few things we'll look for:

- If an AI summary shaped a decision, check it against the transcript or the data and note the timestamp or row. The transcripts are messy and a confident summary can be wrong.
- We'll open your code with you in the interview and ask how one job gets from the data files onto Mel's list, so make sure you can find your way around it.
- Use whatever stack you're comfortable with. JavaScript, TypeScript and Python are all fine, so is anything else that's common and well supported.
- Send us your AI log (more on that below).

## Keep it small

A local demo is plenty. No hosting, no logins, no real email or file connections. Loading the snapshot files is fine. It does need to run from a fresh copy with a few commands, which you put in your notes. Don't spend time making it pretty. And if you write one automated check, put it on the rule you think is most likely to go wrong.

You'll spot plenty more you could build. Write it down and leave it.

Roughly, we'd expect 45 minutes reading and working out the jobs, an hour and a quarter building, 20 minutes on the late call and 25 on notes and the recording.

## What to send

- Your code, as a link to a private repo (ask us who to give access to) or a zip
- The recording (any screen recorder, camera optional, one take is fine)
- `NOTES.md`, using [the notes template](associate-fde-notes-template.md). A few lines per section.
- Your AI log. An export of your main chat or agent sessions as they happened. If your tools won't export, paste your main prompts into `AI-LOG.md` with a line on what you did with each answer. Don't tidy it up, we're not marking the writing. Do take out any passwords, API keys or anything personal.

Send them to whoever sent you this.

## How we'll look at it

- **Reading the problem.** Did you work out what's really going on with Friday's jobs, notice where people disagree, and can you point to where each answer came from?
- **Does it work.** Can we run it from your notes, do something, and see Mel's list change? Do the answers match the evidence, and are the open questions visible?
- **How you used AI.** Did you move quickly, check what the tools gave you, and can you explain the parts that matter?
- **The late call.** Did your product change in a small, sensible way?
- **The recording.** Would Tess and Mel recognise their Friday, and know what you need from them?

For this role we lean hardest on whether it works, how you used AI and how you handled the late call.

## The interview

We'll run your code and watch your recording before we meet. The interview takes about 45 minutes, with one of our engineers playing your senior on the job.

You'll show us your product and walk one job from the data through to Mel's list, and we'll ask where a couple of your answers came from. Then something at Saltbush will change and you'll make one small change to your product live, sharing your screen and using whatever tools you normally use, AI included. So have the project running and your tools open. It's fine if you don't finish, we're more interested in how you go about it. We'll finish by looking at your AI log together.

If something in the brief doesn't make sense, or you need an adjustment to the format or timing, just ask. If something about the client is unclear, do what you'd do on a real job: make a call, write down what you assumed, and note the question you'd ask them.
