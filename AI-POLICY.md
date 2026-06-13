# AI Collaboration Policy

*How I work with AI tools across my projects — what I use them for, what I won't share with them, and how I disclose their involvement.*

**Version 1.0 · Last updated 2026-06-13**

> I'm accountable for everything I ship, regardless of how it was produced. This document is my standing answer to "how was this made, and where do you draw the line?" It applies to all my projects — public and private — and to my personal and professional use of AI.

---

## 1. Purpose & scope

- This policy applies to all my repositories (public and private) and to my general practice of building with AI.
- "AI tools" means LLM assistants and generative models (primarily Claude), coding assistants, image/video/audio generators, and agents built on them.
- **Precedence:** external obligations — an employer, a client, an NDA, a platform's terms, the law — override this policy. This policy overrides my personal convenience. When rules conflict, I follow the stricter one.
- This is a living document (see §10).

## 2. Principles

1. **Accountability is mine.** AI is a collaborator, not an author of record. I review, understand, and stand behind whatever I publish. "The AI wrote it" is never an excuse for a defect, a license violation, or a false claim.
2. **Transparency proportional to impact.** I disclose AI involvement in proportion to how much it shaped the result (see §9) — not every keystroke, but never hidden where it matters.
3. **AI amplifies judgment; it doesn't replace it.** I use AI to think faster and wider, not to outsource decisions — especially decisions with money, safety, or someone else's trust attached.
4. **Respect the commons I build on.** My work draws on open-source code, communities, and others' creative labor. I attribute, license honestly, and don't pass off as wholly mine what was substantially generated.
5. **Protect what isn't mine to share.** Secrets, other people's data, and confidential work don't go into prompts (see §4).

## 3. When & how I use AI

I think about AI use along a ladder, from "lean in freely" to "AI never decides." Where a task sits depends on the cost of being wrong.

| Context | How I use AI | The line |
|---------|--------------|----------|
| **Code & tooling** | Freely — drafting, refactoring, debugging, test-writing, boilerplate. | I read and understand it before it ships. I don't merge code I can't explain. |
| **Writing & docs** | Collaboratively — drafting, editing, tightening. | The ideas and claims are mine and verified. AI doesn't invent facts I then assert. |
| **Creative media (art, prose, video)** | As a tool, where I choose to. | If AI *generated* (not just assisted) a published artifact, I disclose its provenance (Tier 3, §9). |
| **Research & learning** | Freely, as a starting point. | I verify anything load-bearing against a primary source before relying on it. |
| **Financial analysis** | For computation, modeling, and explanation only. | **AI never executes, recommends to others, or moves money. A human makes and places every decision.** |

The rule underneath the table: **the higher the stakes of being wrong, the more I verify by hand and the less I let AI decide.**

## 4. Confidential & sensitive boundaries

These are red lines. They never go into a prompt, a context window, or any AI tool that transmits or retains them:

1. **Secrets & credentials.** API keys, account and brokerage credentials, OAuth tokens, signing keys, `.env` contents. If leaking it would let someone act as me or spend my money, it never touches a prompt — and it never gets committed.
2. **Work I do for others.** Anything covered by an employer relationship, a client agreement, or an NDA. I follow the *other party's* AI rules first; absent explicit permission, I assume their code, data, and plans may **not** be shared with AI tools. _(Personalize: list your actual obligations and any approved tools here.)_
3. **Real people's data.** Personal information about identifiable people — collaborators, players, contacts — and my own PII beyond what's already public. I don't paste it, and I don't ask AI to infer or store it.
4. **Financial specifics.** Real account balances, positions, and trade history. I can model and analyze with abstracted or synthetic figures; I don't hand my actual financial state to a tool that retains it.

When in doubt, I treat information as sensitive until I've decided otherwise — not the reverse.

## 5. Quality control

Producing something with AI doesn't lower my bar; it raises my obligation to check, because AI is fluent enough to be convincingly wrong.

- **I review everything before it ships.** If I don't understand it, it doesn't go in.
- **I test what's testable.** AI-written code gets the same tests, runs, and verification as code I wrote by hand.
- **No unverified claims.** I don't let AI-authored docs, READMEs, or comments assert things I haven't confirmed.
- **I vet AI-suggested dependencies and snippets** for license, provenance, and security before adopting them — generated code can reproduce vulnerabilities or incompatibly-licensed material.
- **Security-sensitive and money-touching code gets extra scrutiny, by hand, every time.**

## 6. Ethics in my field

The issues that actually come up for open-source software and published creative work:

- **Attribution & licensing of generated code.** AI can surface code that resembles licensed work. I keep my projects' licenses honest, attribute where attribution is due, and don't represent substantially-generated work as wholly hand-authored where that distinction matters.
- **Provenance of generated media.** Where AI generates art, prose, or video that ships in a published artifact, I disclose it (Tier 3, §9). I don't pass off generated media as hand-made, and I stay mindful of the rights and labor of the creators whose work trained these models.
- **Community norms.** I publish into communities that have their own evolving expectations about AI. I honor those norms where they exist, and default to honesty where they don't.
- **Sensitive or mature content.** Where a project handles mature or sensitive themes, I keep it clearly fictional, appropriately labeled, and within platform rules — and I don't use AI to generate content that targets real people or crosses into harm.
- **Financial ethics.** My financial tooling exists for my own discipline and analysis. I don't publish AI-generated trading advice for others, and I don't let automation place trades.

## 7. Who's affected

My AI use touches more people than just me. Each is owed something:

- **Users of my tools** — software that works, is honestly described, and won't surprise them with hidden behavior. → I verify and disclose.
- **The communities I publish to** — respect for their norms and their trust. → I follow community standards and don't flood them with low-effort generated output.
- **Contributors** — the right to know a project's AI stance before they invest effort. → That's what `AI-USE.md` is for.
- **Creators whose work trained the models** — acknowledgment that my fluency is built partly on their labor. → I attribute, license honestly, and stay humble about authorship.
- **Employers & clients** — their confidentiality honored without exception. → §4.2.
- **My future self** — work I can still understand, maintain, and stand behind. → I don't ship what I can't explain.

## 8. Decision test for the gray areas

When a situation makes me hesitate, I run it through five questions:

1. **Is it mine to share?** Does this information or code belong to someone else? If yes, stop until I have permission.
2. **Whose data is in here?** Secrets, credentials, or real people's personal information? If yes, it doesn't go in.
3. **Could this mislead?** Would anyone be wrong about who made it, how it works, or whether it's true? If yes, disclose or fix.
4. **What's the cost of being wrong?** Money, safety, someone's trust? The higher it is, the more I verify by hand and the less I let AI decide.
5. **Would I be comfortable if this were public?** If the way I used AI here came to light, would I stand behind it? If not, that's my answer.

If a case is still unclear after these, I default to the more cautious, more transparent option.

## 9. Disclosure & attribution

I disclose AI involvement in proportion to how much it shaped the result.

| Tier | When | What I do |
|------|------|-----------|
| **0 — Incidental** | Autocomplete, minor edits, throwaway help | Nothing. AI here is like spell-check. |
| **1 — AI-assisted project** | AI was a meaningful collaborator across the work | Standing disclosure: a README footer line + `AI-USE.md` in the repo |
| **2 — AI-driven design** | AI substantially shaped architecture or key decisions | Tier 1 **plus** a note in the README or relevant PR describing the role |
| **3 — AI-generated artifact** | AI generated published prose, art, video, or a real-stakes decision input | Tier 1 **plus** an explicit provenance line on the artifact itself |

**Templates (copy-paste):**

*README footer — Tier 1:*
```markdown
---
Built with AI assistance (primarily Claude), under my AI Collaboration Policy: https://github.com/themrbeasley/ai-policy/blob/main/AI-POLICY.md
See AI-USE.md in this repo for project specifics.
```

*PR / commit co-author trailer — when AI did substantial drafting:*
```
Co-Authored-By: Claude <noreply@anthropic.com>
```

*Design-role note — Tier 2:*
```markdown
> AI involvement: the [architecture / data model / X] of this project was developed in
> collaboration with AI. I reviewed, tested, and am accountable for the result.
```

*Media provenance line — Tier 3:*
```markdown
> Provenance: the [icons / flavor text / video] in this release were AI-generated and
> curated/edited by me.
```

**When I say more** than the tier requires — I escalate disclosure when any of these is true:

- Someone **directly asks** how it was made.
- The output could be **mistaken for solely human work** in a context where that matters (a credit, a portfolio, a commission).
- A **platform, license, or community rule** requires it.
- The work carries **real stakes** for someone relying on it.

In a gray area, I'd rather over-disclose than under-disclose.

## 10. Living document

This reflects how I work today, not a permanent contract. I revise it as tools, norms, and my own practice change. Each version is dated; the current version governs.

- **v1.0 — 2026-06-13** — Initial policy.
