<p align="center">
  <img src="assets/banner.png" alt="Job Hunt Skills — An open-source toolkit for a smarter job search. Built and maintained by Remotivated." width="800">
</p>

# Job Hunt Skills

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Built by Remotivated](https://img.shields.io/badge/Built%20by-Remotivated-08104E?logoColor=white)](https://remotivated.com/?utm_source=github&utm_medium=repo&utm_campaign=job-hunt-skills&utm_content=badge)
[![Follow on LinkedIn](https://img.shields.io/badge/Follow%20on%20LinkedIn-0077B5?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jimatremotivated/)

Practical AI-assisted skills, prompts, guides, and templates to give you an edge in your job search. Open source and free — designed to work with the AI subscription you already pay for.

Most paid "AI for job seekers" tools optimize for volume: auto-applying at scale, filling applications with LLM hallucinations and AI slop. Job Hunt Skills takes the opposite approach. It helps you turn real experience into stronger resumes, cover letters, company research, interview prep, LinkedIn copy, and proof assets — using Codex, Claude Code, Cowork, ChatGPT, Gemini, or any LLM you already have access to. Simple enough to use as a prompt library, structured enough to run as your full job search system, and strict about not inventing claims.

It also compounds. Every verified bullet, story, or proof point you confirm during one application is offered for capture into your canonical files, so each tailoring starts from richer source material than the last.

> **Read the full guide:** [Nothing earned is lost: build a job search that compounds](https://remotivated.com/resources/nothing-earned-is-lost?utm_source=github&utm_medium=repo&utm_campaign=job-hunt-skills&utm_content=readme-guide) explains the thinking behind this toolkit, and why a job search should get easier with every application.

## Contents

- [Start Here](#start-here) — pick your install path
- [What You Can Do](#what-you-can-do)
- [How The Workflow Fits Together](#how-the-workflow-fits-together)
- [New To Codex, Claude Code, Cowork, Plugins, Or Skills?](#new-to-codex-claude-code-cowork-plugins-or-skills)
- [Use The Codex Plugin](#use-the-codex-plugin)
- [Use The Claude Code Plugin](#use-the-claude-code-plugin)
- [Use The Cowork Plugin](#use-the-cowork-plugin)
- [Start With These Skills](#start-with-these-skills)
- [Use The Prompts](#use-the-prompts)
- [Read The Guides](#read-the-guides)
- [Example Outputs](#example-outputs)
- [Real Submission-Ready Files](#real-submission-ready-files)
- [Optional Scripts Companion](#optional-scripts-companion)
- [Repository Map](#repository-map)
- [Philosophy](#philosophy)
- [Contributing](#contributing)

## Start Here

Choose the path that matches how you want to work.

| Path | Best for | First action |
| --- | --- | --- |
| Codex plugin | You want guided skills in Codex CLI or the ChatGPT desktop app with local file access. | [Install the plugin](#use-the-codex-plugin), open your job-search folder, then ask `Help me get started.` |
| Claude Code plugin | You are comfortable opening a terminal and want Claude to read and write local job-search files. | [Install the plugin](#use-the-claude-code-plugin), then ask `Help me get started.` |
| Cowork plugin | You want the same guided workflows in Claude Desktop without living in the terminal. | [Install the plugin in Cowork](#use-the-cowork-plugin), choose a local folder, then ask `Help me get started.` |
| Prompt library | You want to use ChatGPT, Gemini, Claude.ai, or another LLM without plugin access. | Jump to [Use The Prompts](#use-the-prompts) or open [prompts/README.md](prompts/README.md). |
| Manual clone | You want to inspect the repo, run scripts, or use Claude Code from a local checkout. | See the [clone fallback](#use-the-claude-code-plugin) and load the plugin folder from your clone. |

After installation, [Getting Started](GETTING-STARTED.md) walks through the first useful week: build one source work document, research one real company, tailor one application, and prepare for one interview.

## What You Can Do

- **Build** resumes and CVs with an interactive interview or enhance your existing one
- **Tailor** per-role applications without inflating claims.
- **Research** companies and roles before spending serious time applying.
- **Prep** for interviews and track them through to offer.
- **Sharpen** LinkedIn headline, About, and Experience sections.
- **Show** your work with case studies and proof assets.
- **Verify** every claim before you hit send.
- **Grow** your canonical evidence base — verified facts and stories from each application feed back into your source files, so the next one starts ahead.

## How The Workflow Fits Together

<p align="center">
  <img src="assets/jobseeker-workflow.svg" alt="Jobseeker workflow: from canonical source documents in my-documents/, through company-research, resume-tailor, and claim-check for each posting, into per-role application folders, then submit and interview, with a feedback loop back into the source documents.">
</p>

The main workflow is intentionally simple:

1. Build a source resume or CV that captures the real story in depth.
2. Save proof points, constraints, preferences, and applications in local files.
3. Research a company before deciding whether to spend serious time applying.
4. Tailor a resume and (and cover letter if required) for each role.
5. Claim-check the final materials against canonical docs to keep your LLM honest.
6. Prepare for interviews using the same source material, story bank, and company research.
7. Track interviews, follow-ups, offers, and negotiation notes.

Everything else in the repo supports that loop.

After each tailoring run, the skills offer to capture meaningfully new facts you verified during that application into your source resume, story bank, or proof assets. The more you use it, the less work each application takes as your past resumes build the context for your future ones.

## New To Codex, Claude Code, Cowork, Plugins, Or Skills?

You do not need to understand the internals to use this repo, but these terms help:

- **Codex** is OpenAI's coding and file-working agent, available in Codex CLI, the Codex IDE extension, and the ChatGPT desktop app.
- **Claude Code** is Anthropic's terminal-based agent. You open a folder, start `claude`, and ask it to work with files in that folder.
- **Cowork** is the Claude Desktop agentic workspace. It uses a graphical app instead of a terminal and can work on local files you choose to share.
- **Plugins** are installable bundles of agent capabilities. This plugin packages the job-search workflows in this repo.
- **Agent Skills** are focused workflows such as `resume-builder`, `company-research`, and `claim-check`. An agent can select one from your request, or you can invoke one explicitly.

The practical difference from a normal chat is file access. With Codex, Claude Code, or Cowork, the skills can keep your source documents, story bank, reports, and application folders together in a local workspace. With prompt-only use, you paste the relevant material yourself and manually verify the output.

## Use The Codex Plugin

Use this path if you want Job Hunt Skills in Codex CLI or Codex in the ChatGPT desktop app.

Prerequisites:

- A current Codex installation with plugin support.
- A folder where you want your job-search files to live.

Add the repository marketplace and install the plugin:

```bash
codex plugin marketplace add Remotivated/job-hunt-skills
codex plugin add job-hunt-skills@remotivated
```

Open or `cd` into your chosen job-search folder before starting Codex. Then use a plain-language request:

```text
Help me get started.
```

For explicit invocation, choose the installed skill from Codex's skill selector or use:

```text
$job-hunt-skills:get-started
```

Codex CLI works directly from the folder you opened. In the ChatGPT desktop app, make your chosen folder available with the app's current folder/workspace control before asking a skill to save anything. Job Hunt Skills stores resumes, applications, reports, and notes under that folder's `my-documents/`; it does not upload them to a service operated by this repository.

If the plugin or a newly updated skill does not appear, start a new Codex session. To refresh a marketplace snapshot after an update:

```bash
codex plugin marketplace upgrade remotivated
```

Optional: the [scripts companion](#optional-scripts-companion) installs from the same marketplace with `codex plugin add job-hunt-skills-tools@remotivated`.

## Use The Claude Code Plugin

Use this path if you want a terminal workflow and local markdown files.

Prerequisites:

- Claude Code installed.
- A Claude plan that supports plugins and skills.
- A folder where you want your job-search workspace to live.

Start Claude Code in that folder:

```bash
claude
```

Then run these commands inside Claude Code:

```text
/plugin marketplace add Remotivated/job-hunt-skills
/plugin install job-hunt-skills@remotivated
/reload-plugins
```

Start with a plain-language request:

```text
Help me get started.
```

If you prefer explicit commands, use `/job-hunt-skills:get-started`. The plugin also includes quick slash commands such as `/job-hunt-skills:resume-builder` and `/job-hunt-skills:cover-letter`.

Optional: the [scripts companion](#optional-scripts-companion) installs from the same marketplace with `/plugin install job-hunt-skills-tools@remotivated`.

Clone fallback: clone the repository anywhere, then start Claude Code from your job-search folder with the plugin folder from your clone. The installable plugin lives in `plugins/job-hunt-skills/`; the rest of the repository is examples, prompts, and contributor tooling.

```bash
git clone https://github.com/Remotivated/job-hunt-skills.git ~/job-hunt-skills
cd ~/Documents/job-hunt   # your job-search folder, not the clone
claude --plugin-dir ~/job-hunt-skills/plugins/job-hunt-skills
```

To load the optional companion from the clone too, add `--plugin-dir ~/job-hunt-skills/plugins/job-hunt-skills-tools`.

The skills will not save job-search files inside the clone itself; they ask you to use a folder of your own instead.

## Use The Cowork Plugin

Use this path if you want the guided workflows in Claude Desktop. Cowork users on any paid plan (Pro, Max, Team, Enterprise) can install the plugin via custom upload:

![Cowork install walkthrough](assets/setup-walkthrough.gif)

1. Download the latest ZIP: [job-hunt-skills.zip](https://github.com/Remotivated/job-hunt-skills/releases/latest/download/job-hunt-skills.zip). This release artifact is packaged so the plugin manifest sits at the root of the ZIP, which is what Cowork's custom upload expects (the default GitHub source ZIP wraps everything in an extra folder and will not install).
2. In Cowork, open **Customize → Browse plugins**.
3. Use the custom-upload option and select the ZIP.
4. **Pick a local folder for your job-search files when prompted — don't skip this step.** This is where your resume, cover letters, applications, and notes get saved. Any folder you control is fine (your Documents folder is a common choice). Without this, Claude has no place on your computer to save what you generate. If you do skip it, just ask `Help me get started.` and Claude will walk you through setting one up before writing anything.
5. Ask `Help me get started.`

Cowork is best when you want the agent to work through a multi-step task while keeping progress visible. Your Claude plan and Anthropic account govern model usage; this repo itself does not run a hosted service or collect your job-search files.

## Start With These Skills

| Skill | Use it when... | Guide |
| --- | --- | --- |
| [get-started](plugins/job-hunt-skills/skills/get-started/SKILL.md) | You are new and want the fastest path to a first draft. | [Read the full guide](https://remotivated.com/resources/nothing-earned-is-lost?utm_source=github&utm_medium=repo&utm_campaign=job-hunt-skills&utm_content=readme-get-started) |
| [resume-builder](plugins/job-hunt-skills/skills/resume-builder/SKILL.md) | You want to build or update a resume/CV-format work document. | [Read the full guide](https://remotivated.com/resources/nothing-earned-is-lost?utm_source=github&utm_medium=repo&utm_campaign=job-hunt-skills&utm_content=readme-resume-builder) |
| [opportunity-evaluator](plugins/job-hunt-skills/skills/opportunity-evaluator/SKILL.md) | You found a posting and want a pursue, hold, or skip call backed by your own experience before you invest time. | [Read the full guide](https://remotivated.com/resources/job-hunt-prompt-library?utm_source=github&utm_medium=repo&utm_campaign=job-hunt-skills&utm_content=readme-opportunity-evaluator#2-opportunity-evaluator-should-you-go-for-this-one) |
| [resume-tailor](plugins/job-hunt-skills/skills/resume-tailor/SKILL.md) | You have a specific job posting and want targeted materials. | [Read the full guide](https://remotivated.com/resources/tailor-the-argument-not-the-facts?utm_source=github&utm_medium=repo&utm_campaign=job-hunt-skills&utm_content=readme-resume-tailor) |
| [company-research](plugins/job-hunt-skills/skills/company-research/SKILL.md) | You want to decide whether a company or role is worth your time. | [Read the full guide](https://remotivated.com/resources/how-to-research-a-company-before-applying?utm_source=github&utm_medium=repo&utm_campaign=job-hunt-skills&utm_content=readme-company-research) |
| [cover-letter](plugins/job-hunt-skills/skills/cover-letter/SKILL.md) | You only need a specific cover letter. | [Read the full guide](https://remotivated.com/resources/job-hunt-prompt-library?utm_source=github&utm_medium=repo&utm_campaign=job-hunt-skills&utm_content=readme-cover-letter#7-cover-letter-proof-not-flattery) |

Once you have traction, add [interviewing](plugins/job-hunt-skills/skills/interviewing/SKILL.md) to manage interview-stage notes, [interview-coach](plugins/job-hunt-skills/skills/interview-coach/SKILL.md) for deep prep, and [resume-auditor](plugins/job-hunt-skills/skills/resume-auditor/SKILL.md) for a harder critique.

### Optional Skills

| Skill | What it does | Guide |
| --- | --- | --- |
| [resume-auditor](plugins/job-hunt-skills/skills/resume-auditor/SKILL.md) | Gives direct resume feedback instead of generic praise. | [Read the full guide](https://remotivated.com/resources/job-hunt-prompt-library?utm_source=github&utm_medium=repo&utm_campaign=job-hunt-skills&utm_content=readme-resume-auditor#1-resume-audit-the-30-second-test) |
| [interview-coach](plugins/job-hunt-skills/skills/interview-coach/SKILL.md) | Builds an interview prep brief from your actual experience. | [Read the full guide](https://remotivated.com/resources/remote-interview-framework?utm_source=github&utm_medium=repo&utm_campaign=job-hunt-skills&utm_content=readme-interview-coach) |
| [interviewing](plugins/job-hunt-skills/skills/interviewing/SKILL.md) | Tracks interview stages, notes, and follow-ups. | [Read the full guide](https://remotivated.com/resources/sustainable-job-search-system?utm_source=github&utm_medium=repo&utm_campaign=job-hunt-skills&utm_content=readme-interviewing) |
| [linkedin-optimizer](plugins/job-hunt-skills/skills/linkedin-optimizer/SKILL.md) | Audits and rewrites LinkedIn sections. | [Read the full guide](https://remotivated.com/resources/job-hunt-prompt-library?utm_source=github&utm_medium=repo&utm_campaign=job-hunt-skills&utm_content=readme-linkedin-optimizer#8-linkedin-audit-the-credibility-read) |
| [proof-asset-creator](plugins/job-hunt-skills/skills/proof-asset-creator/SKILL.md) | Helps turn experience into case studies and portfolio proof. | [Read the full guide](https://remotivated.com/resources/proof-assets-for-job-seekers?utm_source=github&utm_medium=repo&utm_campaign=job-hunt-skills&utm_content=readme-proof-asset-creator) |
| [claim-check](plugins/job-hunt-skills/skills/claim-check/SKILL.md) | Checks final materials for unsupported or inflated claims. | [Read the full guide](https://remotivated.com/resources/tailor-the-argument-not-the-facts?utm_source=github&utm_medium=repo&utm_campaign=job-hunt-skills&utm_content=readme-claim-check) |

## Use The Prompts

If you use ChatGPT, Gemini, Claude.ai, or another LLM without plugins, start with the copy/paste prompts in [prompts/](prompts/). No installation, no local files — each one is built to deliver something useful in its first response.

| Prompt | Use it when... |
| --- | --- |
| [resume-audit](prompts/resume-audit.md) | You want the 30-second hiring-manager read: verdict, scorecard, worst bullets rewritten. |
| [opportunity-evaluator](prompts/opportunity-evaluator.md) | You found a posting and want a fit table, a constraints check, and a pursue / hold / skip call. |
| [resume-tailor](prompts/resume-tailor.md) | You found a real posting and want a repositioned resume plus a pre-send checklist. |
| [company-research](prompts/company-research.md) | You want a verdict and graded report card before spending hours on an application. |
| [interview-prep](prompts/interview-prep.md) | You want the make-or-break questions, then a live mock interviewer. |
| [resume-builder](prompts/resume-builder.md) | You need a source resume or UK/EU CV built by interview, not by form. |
| [cover-letter](prompts/cover-letter.md) | You need one letter that leads with proof and couldn't be sent anywhere else. |
| [linkedin-audit](prompts/linkedin-audit.md) | You want a five-second credibility read of your headline, then a guided profile audit. |
| [proof-asset](prompts/proof-asset.md) | You want a case study or portfolio piece that shows how you think. |
| [claim-check](prompts/claim-check.md) | You are about to hit send and want the truth pass first. |
| [ai-assistance-check](prompts/ai-assistance-check.md) | You used AI on something and want to know if you can defend it in the room. |

Every prompt refuses to invent metrics, tools, or experience — when a stronger output would need a fact you didn't provide, you get a question instead of a fabrication. The last word is yours: treat each prompt's verification list as a blocker, not a suggestion.

## Read The Guides

The guides explain the methodology behind the skills and prompts.

| Guide | What it covers |
| --- | --- |
| [Resume Philosophy](plugins/job-hunt-skills/guides/resume-philosophy.md) | Outcomes, angles, and honest tailoring. |
| [ATS Myths](plugins/job-hunt-skills/guides/ats-myths.md) | What ATS systems do and do not do. |
| [AI Assistance Boundaries](plugins/job-hunt-skills/guides/ai-assistance-boundaries.md) | Where AI help ends and misrepresentation starts. |
| [Company Research](plugins/job-hunt-skills/guides/company-research.md) | A practical employer vetting process. |
| [Remote Job Market](plugins/job-hunt-skills/guides/remote-job-market.md) | Why remote roles need sharper targeting. |
| [Interview Framework](plugins/job-hunt-skills/guides/interview-framework.md) | How to prepare and what to ask back. |
| [Networking](plugins/job-hunt-skills/guides/networking-guide.md) | A low-cringe relationship-building rhythm. |
| [Proof Assets](plugins/job-hunt-skills/guides/proof-assets.md) | How to show evidence beyond a resume. |
| [Negotiation](plugins/job-hunt-skills/guides/negotiation-guide.md) | How to handle offers and tradeoffs. |
| [Sustainable Search](plugins/job-hunt-skills/guides/sustainable-search.md) | Weekly pacing that does not burn you out. |

## Example Outputs

<p align="center">
  <img src="examples/screenshots/maya-chen-resume.png" alt="Senior backend tech lead, US resume" width="32%">
  <img src="examples/screenshots/devon-park-resume.png" alt="Bootcamp grad and former teacher, US resume" width="32%">
  <img src="examples/screenshots/avery-castillo-resume.png" alt="Senior solutions engineer, US resume" width="32%">
</p>

<p align="center"><sub>Senior backend tech lead | Bootcamp grad and former teacher | Senior solutions engineer — all US resumes.</sub></p>

Source markdown and rendered PDFs for each example live in [examples/](examples/). All three are synthetic personas, generated end-to-end through the same pipeline real users get.

## Real Submission-Ready Files

Most AI job-search tools stop at copy-paste output. This one produces real files you can attach. The skills save markdown first, run a pre-export check for leftover placeholders, template notes, and copy-paste characters, then produce `.docx` and `.pdf` next to each document from one written layout (single column, Georgia 10.5 pt, navy section rules, Letter or A4).

Output depends on what your assistant can do, and you are always told which you got:

- **Your assistant can make Word and PDF files** — it makes both from the layout, plus an `.html` page that previews it in any browser.
- **It can make only one, or neither** — you get what it can make, plus the markdown and a print-ready `.html` page you can print to PDF from any browser or open in Word or Google Docs.
- **With the optional companion** — the [scripts companion](#optional-scripts-companion) typesets `.docx`, `.pdf`, and `.html` with the same layout on every computer.

DOCX and PDF remain canonical for submission.

## Optional Scripts Companion

Job Hunt Skills itself is text only: it contains no scripts or other code and works fully on its own. [Job Hunt Skills Tools](plugins/job-hunt-skills-tools/) is a separate, optional plugin in the same marketplace for people who want local Node scripts:

- **Typeset export.** `.docx`, `.pdf`, and `.html` with a consistent layout on every computer. PDFs embed the vendored [Gelasio](https://fonts.google.com/specimen/Gelasio) fonts (SIL OFL, metric-compatible with Georgia), and are typeset with [Typst](https://typst.app) when it is installed (`brew install typst` / `winget install --id Typst.Typst` / `snap install typst`).
- **Locked tracker and report writes,** so two sessions never interleave a write.
- **Posting fingerprints,** so a re-pasted posting is recognised without its link.

Install it next to the main plugin, from the same marketplace:

```text
/plugin install job-hunt-skills-tools@remotivated          (Claude Code)
codex plugin add job-hunt-skills-tools@remotivated         (Codex)
```

It needs Node 22 or newer and no `npm install` step. Job Hunt Skills uses it when its skills are available and follows its own written procedures when they are not. The Cowork ZIP contains the main plugin only.

From a clone, the same scripts run directly:

```bash
npm run export -- my-documents/resume.md my-documents/coverletter.md
```

## Repository Map

| Path | What it contains |
| --- | --- |
| [plugins/job-hunt-skills/](plugins/job-hunt-skills/) | The installable plugin: everything Codex, Claude Code, and Cowork load. |
| [plugins/job-hunt-skills/skills/](plugins/job-hunt-skills/skills/) | Shared Codex, Claude Code, and Cowork skills. |
| [plugins/job-hunt-skills/guides/](plugins/job-hunt-skills/guides/) | Job-search methodology and decision support. |
| [plugins/job-hunt-skills/templates/](plugins/job-hunt-skills/templates/) | Resume, CV, and cover letter scaffolds. |
| [plugins/job-hunt-skills-tools/](plugins/job-hunt-skills-tools/) | The optional companion plugin: tracker, report, and document export scripts, vendored modules, fonts, and the Typst template. |
| [prompts/](prompts/) | Copy/paste prompts for any LLM. |
| [examples/](examples/) | Synthetic sample outputs with rendered files. |
| [scripts/](scripts/) | Tests, quality checks, and build scripts for contributors. |

## Philosophy

- Write for humans first. ATS compatibility is clean formatting, not magic.
- Tailor the argument, not the facts.
- Research companies before spending serious time applying.
- Use the AI you already pay for. No new subscriptions, no auto-apply middleman.
- AI should sharpen your thinking, not replace your judgment.
- Nothing earned is lost. Verified evidence from every application flows back into your canonical files, so the system gets better the more you use it.

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). 

## License

MIT. See [LICENSE](LICENSE) for details.
