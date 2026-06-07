---
name: nahids-notebook-idea-generator
description: Use this skill whenever generating, refining, or pressure-testing newsletter topic ideas for Nahid's Notebook after recent screenshots, local files, Notion pages, Threads, workflow notes, or completed newsletter episodes have been gathered. This skill is especially important for weekly newsletter idea automations, "is this too similar?", "find the gap", "give me 3-6 ideas", and requests where ideas must be practical, non-obvious, grounded in Nahid's usage, immediately usable by non-technical operators, and compared against random Done newsletter episodes rather than only the most recent posts.
---

# Nahid's Notebook Idea Generator

Use this skill after the source-gathering phase. The automation or agent should still collect screenshots, recent local files, Notion pages, thread/topic notes, and completed newsletter episodes first. This skill is the judgment layer that turns that evidence into strong approval-ready topic ideas.

The goal is not merely "not repeated." The goal is to surface newsletter topics that feel like Nahid's Notebook: practical AI workflows for everyday people, creators, solopreneurs, operators, and non-technical professionals who want to use AI in real work today.

## Core Standard

A good topic has all of these:

- A named input, tool, or work object: screenshot, long email, webinar page, sales page, meeting transcript, Notion page, Google Translate camera, FigJam board, Perplexity query, Claude Code session, etc.
- A real Nahid source: screenshot filename, Notion page title, thread note, workflow note, or completed issue used for comparison.
- Immediate application: the reader can try the workflow the same day without building an app or understanding AI theory.
- A practical outcome: save time, make a better decision, create a work artifact, reduce repeated work, avoid wasted effort, improve a customer/client experience, or turn information into action.
- A specific angle that could plausibly only come from Nahid's recent work, experiments, notes, or screenshots.

Reject ideas that only say:

- "Make AI do X."
- "Use AI to think before planning."
- "How I use AI to test an idea."
- "AI productivity tips."
- "Using AI better."
- "AI tools for creators."

Those are frames, not newsletter topics. Convert them into named, try-today workflows or drop them.

## Source Comparison Workflow

When completed newsletter episodes are available, compare against both recent and random older Done issues.

Do not only check the newest 5. Sample across the archive so the new idea matches the newsletter's successful style, not just avoids the latest titles.

Recommended sample set:

1. The newest 3-5 Done episodes.
2. 3-5 random older Done episodes.
3. Any Done episode with overlapping tool/topic keywords.
4. Any Doing episode that is likely to publish soon, noting that it is not Done but may still be too close.

For each sampled Done episode, extract:

- Title.
- Tool/input.
- Practical use case.
- "Try this today" move.
- Reusable style pattern.

Then compare each candidate idea by:

- Topic overlap: same tool, same use case, or same practical outcome?
- Reader action overlap: would the reader do almost the same workflow?
- Style extension: does this feel like a natural extension of the archive's practical style?
- Gap: what exact workflow has not been taught yet?

## The Gap Test

For each candidate, name the gap in one sentence:

`This fills the gap between [covered topic] and [new practical reader action].`

Examples:

- `This extends meeting-note workflows, but the new input is saved screenshots that usually die in a folder.`
- `This extends Deep Research, but moves from research reports to turning a webinar page into a same-day learning sprint.`
- `This extends Perplexity competitor research, but applies the pattern to validating a LinkedIn offer before building an automation.`

If you cannot name the gap specifically, the idea is probably too vague.

## Practicality Test

Every idea must include an "Immediate workflow readers can try" section.

The workflow should be specific enough to copy/paste or do in under 20 minutes. Prefer:

- A prompt.
- A 3-5 step workflow.
- A named input.
- A concrete output.

Weak:

`Ask AI to test your idea before you build.`

Strong:

`Give AI a rough app idea and ask for: 3 buyer hypotheses, 3 LinkedIn post hooks to test demand, 3 DM questions that don't sound salesy, and 1 no-build version I can try manually this week.`

## Topic-Shaping Patterns

Use these patterns to turn raw source material into strong topics.

### Screenshot To Action

Use when sources include saved screenshots, screen recordings, or UI captures.

Frame:

- People save screenshots because something felt useful.
- The practical problem is that screenshots rarely become action.
- AI can turn the screenshot into an insight, next step, content angle, or decision.

Good topic shape:

`My screenshot-to-action workflow for ideas I don't want to lose`

### Long Input To One Move

Use when sources include emails, newsletters, event recaps, meeting notes, transcripts, or long docs.

Frame:

- Summaries are often too passive.
- The useful output is a decision, action, follow-up, content idea, or thing to ignore.

Good topic shape:

`How I use AI to turn a long newsletter into one useful move`

### Limits As Operating Habit

Use when sources include model limits, token counts, usage dashboards, plan caps, or context windows.

Frame:

- Limits are not only annoying; they force triage.
- Readers need a budget for which AI work deserves the best model.

Good topic shape:

`The AI usage budget I use when the good model is limited`

### Event Page To Learning Sprint

Use when sources include webinars, product announcements, launch pages, or AI event screenshots.

Frame:

- People save webinars and never extract value.
- AI can create a watch plan, vocabulary list, follow-up tests, and one next experiment.

Good topic shape:

`How I'd turn a webinar page into a mini learning sprint`

### Pre-Build Validation

Use when sources include app ideas, automation ideas, offer notes, outreach notes, n8n/Zapier/Codex build ideas, or business positioning notes.

Frame:

- Building faster is not always the win.
- A non-technical operator can test demand manually before building.

Good topic shape:

`The LinkedIn offer test I'd run before building the automation`

## Output Format

When producing the final idea list, use this structure:

```markdown
## [Number]. [Topic name]

**Audience value:**  
[1-2 grounded sentences explaining why everyday readers care and what work outcome it helps.]

**Source reference:**  
[Exact screenshot filename, Notion page title, thread note, workflow note, or episode used for comparison.]

**Why this is not a repeat:**  
[Name the closest Done/Doing episode and the exact gap this fills.]

**Immediate workflow readers can try:**  
[A copy-paste prompt or 3-5 step same-day workflow.]

**Subject line options:**

1. [Casual subject line]
2. [Casual subject line]
3. [Casual subject line]
```

## Quality Bar

Before finalizing, audit every idea:

- Could a reader try this today?
- Is the source traceable?
- Is it more than a theory or opinion?
- Does it avoid repeating the same workflow taught in a Done episode?
- Does it sound like Nahid, not generic AI advice?
- Is the title specific enough to be a newsletter, not just a concept?

If an idea fails, rewrite it around a named input and a specific output. If it still fails, remove it.

## Subject Line Style

Prefer casual, useful, slightly personal subject lines:

- `I don't ask AI to summarize long emails anymore`
- `The AI workflow I use on screenshots I forgot I saved`
- `What I save the good AI model for`
- `Before I automate it, I'd test this manually`

Avoid hype language:

- game changer
- unlock
- boost
- revolutionize
- supercharge
- 10x your life
- the future of work

## Automation Integration

For recurring weekly newsletter idea automations:

1. Keep the existing date-range, Screen Capture Studio, Notion recent-activity, thread/topic, and Done-episode scan steps unchanged.
2. After gathering evidence, invoke this skill for gap analysis and topic generation.
3. Use this skill to compare candidates against random Done episodes, not only recent ones.
4. Save the final Markdown in the automation's requested destination.
5. Update automation memory with the final topics and any comparison lessons.
