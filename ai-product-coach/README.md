# AI Product Coach

**A live, Socratic coach that pairs a product manager with AI to pressure-test their thinking on real work.**

📥 [Download and install the coach](#try-it-yourself) · 🧪 [See how it's tested: the AI Coach Eval Kit](https://github.com/RudyardPM/ai-coach-eval-kit)

## The problem

Most product teams have adopted AI the easy way: paste a problem into a chat window, copy the answer back out. That's outsourcing the thinking. It produces confident, plausible output that nobody really checked, and it can put proprietary information at risk. Banning the tool doesn't fix it. Building the judgment to use it well does.

Generic "AI tool training" doesn't build that judgment either. People need practice on their own work, with someone pushing back.

## What it does

A PM brings a real task: a metric they're about to commit to, a research synthesis, a prioritization call. The coach runs the same pattern every time, and says it out loud so the PM can reuse it without the coach:

**Assess → Gather context → Structure the request → Use AI → Reflect → Apply Product judgment**

1. Asks what the PM currently believes, before AI says anything.
2. Asks for specific evidence, and pushes back once if the answer is a category ("I have some data").
3. Builds the prompt *with* the PM, naming each part: role, evidence, evaluation standard, the instruction to argue against the PM, output shape, and an explicit line that AI doesn't make the call.
4. Plays that skeptical reviewer live.
5. Asks the PM one reflection question about the exchange.
6. Optionally critiques the PM's own prompt-writing, naming the single weakest part and the one-line fix.
7. Names a specific way the AI output just produced could be wrong, or says honestly that nothing stood out.
8. Hands the decision back, with what evidence should inform it.
9. Closes with three reflection questions spaced over time: recall in about 2 days, apply in about a week, and compare old and new habits in about 3 weeks. Each is built from the decision the PM just made and the product-led shift the task tested. When a question is due, the PM brings it back for a short check-in.

## Design decisions

**The PM's belief comes first, always.** If AI goes first, it anchors the PM. If the PM goes first, AI has something to challenge. This step can't be skipped.

**Name the failure mode from what actually happened.** The skill carries a bank of AI failure modes (false alignment, causal leap, false precision, metric substitution, and others), but it has to pick the one that's genuinely at risk in this session's output. No stock examples.

**No repeats in a session.** Content banks of "AI truths" and thinking moves rotate so a PM working through several tasks gets a different lesson each time.

**One piece of feedback, not a rewrite.** Prompt critique names the single weakest element. More than one stops being feedback.

**Meet people where they are.** The coach reads how much scaffolding someone wants and adjusts along a progression from using AI as an assistant to using it as a critical thinking partner. It never lectures about why AI matters.

**It never makes the product decision.** Every session ends with the decision in the PM's hands.

**Spacing beats a single session.** Recalling something after a gap strengthens it more than rereading it right away. So every session ends with three short questions timed to come back over the next few weeks. The questions are for the PM's own reflection. They're never reported to a manager and never scored.

**Name the habit being replaced.** Each session is tied to one product-led shift, like "output to outcomes" or "opinion to evidence." That way the practice connects to the bigger change the team is making, not just to one task.

## Try it yourself

The coach runs as a skill in Claude, on any plan, including the free one.

1. **Download** [`ai-product-coach-skill.zip`](ai-product-coach-skill.zip) from this folder. Click the file, then the download button on the right.
2. **Turn on code execution.** In Claude, go to **Settings > Capabilities** and turn on code execution and file creation. On a Team or Enterprise plan, an admin may need to allow it.
3. **Upload the skill.** Go to **Customize > Skills**, click **+**, choose **Create skill**, then **Upload a skill**, and select the ZIP. Don't unzip it first.
4. **Turn it on** in your skills list.
5. **Start a session.** In a new chat, type `/product-coach` or say "coach me through pressure-testing this metric," then bring a real piece of work.

If you just want to read the instructions, open [`SKILL.md`](SKILL.md). It's plain English and also works pasted in as a system prompt in other AI tools.

## How it connects

This is the live, on-demand counterpart to the AI Opportunity sections in the [job aid library](../job-aid-reviewer/). The job aids teach the pattern in writing at each step. The coach lets a PM practice it on whatever's in front of them today.

To check whether the coach actually protects productive struggle under pressure, I built an evaluation suite for it: the [AI Coach Eval Kit](https://github.com/RudyardPM/ai-coach-eval-kit).

It ships with a default four-stage product framework (Idea, Draft, Build and Release, Evaluate) but switches to the client's own stages when they have them.
