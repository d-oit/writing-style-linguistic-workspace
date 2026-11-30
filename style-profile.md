# English Writing Style Profile

## Scope and evidence

- Author identity used: Dominik O. / Dominik Oswald, public Medium profile and d-oit developer identity.
- Corpus: six public technical articles, June 18 – November 9, 2026.
- Registers: analytical technical essay; practical engineering walkthrough.
- English variety: not fixed by the available evidence. Use consistent, natural technical English; do not silently impose a strict US/UK profile.
- Confidence: recurring rhetorical and structural patterns are supported; exact frequencies, punctuation quotas, and universal traits are not.

## Cross-register constructions

### C1 — State the thesis early, then establish the problem

- **Linguistic feature:** A direct title/subtitle or opening statement that declares the main position before detailed explanation.
- **Function:** Lets the reader understand the argument or practical value immediately.
- **Evidence:** M01 opens with “The goal is not perfect agents. It is systems that fail well.” M04 opens its framing with “The template set the rails. The harness teaches agents how to stay on them.”
- **Counterexamples / limits:** Some implementation articles begin with a concrete situation or repeated setup cost (M05) rather than a fully stated thesis.
- **Scope:** Both analytical essays and practical engineering walkthroughs.
- **Dosage:** One clear thesis or value proposition near the beginning; do not restate it in every section.
- **Practical effect:** The reader should know what problem the article addresses and what the author thinks matters before reaching implementation details.
- **Confidence:** Hard rule for public technical articles.

### C2 — Use contrast to sharpen a distinction

- **Linguistic feature:** Contrastive clauses, paired statements, negation, and antithesis; often short sentences.
- **Function:** Separates appearance from reality, a local fix from a system-level solution, or a proposed benefit from the actual constraint.
- **Evidence:** M01: “The text looks complete. The system is not.” M02: “I don’t need the model to brainstorm around my YAML. I need a deterministic validator.” M03: “The real value is not the topic. It is the workflow.”
- **Counterexamples / limits:** Not every paragraph needs a contrast. Repeated “not X, but Y” constructions become mechanical if overused.
- **Scope:** Both registers, especially introductions, transitions, and conclusions.
- **Dosage:** Use when a real distinction exists; normally one memorable contrast per major section is enough.
- **Practical effect:** Prefer precise contrasts over inflated claims or generic emphasis.
- **Confidence:** Hard rule for public technical writing.

### C3 — Use short declaratives and fragments as emphasis, not as the default sentence shape

- **Linguistic feature:** Brief independent clauses, sentence fragments, and deliberate repetition placed around longer explanatory sentences.
- **Function:** Creates pace, isolates a conclusion, or gives a technical consequence weight.
- **Evidence:** M01: “The text looks complete. The system is not.” M01 also uses “Less token waste. Less illusion. Less monologue.” M05 uses “Stop configuring. Start building.”
- **Counterexamples / limits:** Detailed explanations and implementation sections use longer compound or complex sentences. Fragment-heavy writing is not appropriate for every paragraph.
- **Scope:** Both registers; strongest in openings, transitions, and closing passages.
- **Dosage:** Use selectively to frame a longer explanation. Avoid a page of one-line fragments.
- **Practical effect:** Vary sentence length intentionally: short claim, explanation, evidence, consequence.
- **Confidence:** Hard rule for public technical writing.

### C4 — Move from problem to mechanism to consequence

- **Linguistic feature:** A problem-led sequence: describe the failure or friction, explain the mechanism, show the validation or operational consequence.
- **Function:** Turns an opinion into an engineering argument and a feature list into a usable explanation.
- **Evidence:** M03 moves from the task to an ordered workflow and then explains validation checks. M04 frames architectural gaps, introduces the harness, and explains how sensors and tests close the loop. D01 identifies duplicated CI work, describes canonical ownership, and explains why unexpected skips must fail.
- **Counterexamples / limits:** A short editorial transition may state a conclusion without a full technical sequence.
- **Scope:** Especially practical engineering walkthroughs; also useful in analytical essays.
- **Dosage:** Use as the main section logic, not as a rigid template for every subsection.
- **Practical effect:** Explain what fails, why it fails, what changes, and how the result is verified.
- **Confidence:** Hard rule for practical engineering walkthroughs.

### C5 — Make constraints and verification explicit

- **Linguistic feature:** Concrete conditions, ordered checks, named files/tools, examples, tables, and explicit failure behavior.
- **Function:** Makes claims testable and tells the reader what actually happens when a condition is not met.
- **Evidence:** M03: “Every search result goes through these checks in sequence.” D01 describes “one canonical owner for blocking quality checks” and distinguishes expected skips from unexpected ones. M05 gives executable commands and explains what each check validates.
- **Counterexamples / limits:** Analytical essays may use fewer implementation details when the purpose is to establish a position.
- **Scope:** Practical engineering walkthroughs.
- **Dosage:** Include the implementation detail needed to reproduce or evaluate the point; avoid padding with unrelated tool inventories.
- **Practical effect:** Replace vague assurances with specific checks, sources, commands, conditions, and failure cases.
- **Confidence:** Hard rule for practical engineering walkthroughs.

### C6 — Use first-person judgement, then support it

- **Linguistic feature:** Direct first-person statements (“I do not…”, “I want…”, “I built…”, “I prefer…”) followed by a reason, example, or operational implication.
- **Function:** Makes the author's position explicit while keeping it accountable to evidence.
- **Evidence:** M01: “I do not buy the simple ‘bigger model, closer to AGI’ story.” M02: “I need a deterministic validator.” M03: “I built this skill around basketball…”
- **Counterexamples / limits:** Implementation descriptions often shift to neutral or impersonal explanation. Do not force “I” into every paragraph.
- **Scope:** Strongest in analytical essays, introductions, decisions, and conclusions; occasional use in walkthroughs.
- **Dosage:** Use when stating an actual judgement, design decision, or ownership claim. Follow it with why.
- **Practical effect:** Prefer a clear, defensible position over detached generic commentary.
- **Confidence:** Hard rule for public technical articles.

## Register profiles

### Register A — Analytical technical essay

Typical genres: opinion, critique, architecture argument, platform analysis.

- Open with a clear thesis or a concise contrast.
- State the author's position directly; do not hide the argument behind neutral filler.
- Use short declaratives to mark important distinctions.
- Develop the argument through consequences, constraints, and concrete examples.
- Use headings to divide the argument into claims, not merely topics.
- Close by returning to the central distinction with a concise, memorable conclusion.
- Avoid exaggerated certainty where the evidence is limited.

### Register B — Practical engineering walkthrough

Typical genres: technical guide, implementation case study, architecture walkthrough, project update.

- Establish the use case and the problem being solved.
- Explain the architecture or workflow before listing incidental implementation details.
- Use numbered steps when order matters.
- Use bullets or tables for comparisons, responsibility boundaries, and checklists.
- Name actual tools, files, commands, conditions, and expected behavior.
- Explain why a choice matters and what it prevents.
- Make failure handling and verification explicit.
- End with practical implications or a concrete next step.

## Syntax, cohesion, and information structure

- Prefer active, explicit clauses when the actor or responsible component matters.
- Use contrastive openings and transitions to distinguish levels of a problem.
- Build paragraphs around one claim and its explanation or evidence.
- Use causal links such as “That is why…”, “This is where…”, and “The distinction matters” only when the relationship is real.
- Use headings as part of the argument's progression.
- Use lists and tables when they clarify sequence, ownership, or comparison; keep explanatory prose around them.
- Use code examples and file paths when they make a technical explanation reproducible, not as decoration.

## Dosage and uncertain observations

- The corpus supports short emphatic sentences and contrastive constructions, but not a fixed sentence-length target.
- The corpus supports direct first-person judgement in analytical writing, but it does not establish a universal first-person ratio.
- The writing contains technical English with mixed regional spelling signals. Do not claim a settled US or UK variety.
- Some articles use strong declarative claims. Preserve the confidence only when the evidence supports it.
- Do not imitate exact titles, signature phrases, metaphors, or complete sentences from the source articles.
