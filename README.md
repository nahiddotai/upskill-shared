# @nahiddotai — skills

Skills I share publicly, synced and published with [Upskill](https://github.com/nahiddotai/upskill).

**[View this as a page →](https://upskill-app.pages.dev/u/nahiddotai)**

Install any of them into your own AI agents:

## [llm-council](plugins/llm-council/README.md)

\"Run any question, idea, or decision through a council of 5 AI advisors who independently analyze it, peer-review each other anonymously, and synthesize a final verdict. Based on Karpathy's LLM Council methodology. MANDATORY TRIGGERS: 'council this', 'run the council', 'war room this', 'pressure-test this', 'stress-test this', 'debate this'. STRONG TRIGGERS (use when combined with a real decision or tradeoff): 'should I X or Y', 'which option', 'what would you do', 'is this the right move', 'validate this', 'get multiple perspectives', 'I can't decide', 'I'm torn between'. Do NOT trigger on simple yes/no questions, factual lookups, or casual 'should I' without a meaningful tradeoff (e.g. 'should I use markdown' is not a council question). DO trigger when the user presents a genuine decision with stakes, multiple options, and context that suggests they want it pressure-tested from multiple angles.\

- **Claude Code:** `claude plugin marketplace add nahiddotai/upskill-shared && claude plugin install llm-council@upskill-shared`
- **Codex:** `codex plugin marketplace add https://github.com/nahiddotai/upskill-shared.git && codex plugin add llm-council@upskill-shared`
- **Cowork / Claude chat:** Customize → Plugins → Personal plugins → + → Add marketplace → `nahiddotai/upskill-shared` → install **llm-council**

## [nahids-notebook-idea-generator](plugins/nahids-notebook-idea-generator/README.md)

Use this skill whenever generating, refining, or pressure-testing newsletter topic ideas for Nahid's Notebook after recent screenshots, local files, Notion pages, Threads, workflow notes, or completed newsletter episodes have been gathered. This skill is especially important for weekly newsletter idea automations, "is this too similar?", "find the gap", "give me 3-6 ideas", and requests where ideas must be practical, non-obvious, grounded in Nahid's usage, immediately usable by non-technical operators, and compared against random Done newsletter episodes rather than only the most recent posts.

- **Claude Code:** `claude plugin marketplace add nahiddotai/upskill-shared && claude plugin install nahids-notebook-idea-generator@upskill-shared`
- **Codex:** `codex plugin marketplace add https://github.com/nahiddotai/upskill-shared.git && codex plugin add nahids-notebook-idea-generator@upskill-shared`
- **Cowork / Claude chat:** Customize → Plugins → Personal plugins → + → Add marketplace → `nahiddotai/upskill-shared` → install **nahids-notebook-idea-generator**

---

Want your own synced, shareable skill library? `claude plugin marketplace add nahiddotai/upskill && claude plugin install upskill@upskill`, then say **"set up upskill"**.

