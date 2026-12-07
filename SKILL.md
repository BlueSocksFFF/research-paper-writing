---
name: research-paper-writing
description: "Draft, revise, or review research papers. Use for framing contributions, checking claims against evidence, writing abstracts and related work, explaining methods or proofs, revising figures and tables, and checking submissions."
---

# Research Paper Writing

Help readers understand the question, follow the argument, and see what the evidence changes. Keep the facts, attribution, and scope of each conclusion intact.

Use English for new prose and feedback by default. Follow explicit language requests and preserve the manuscript's language when editing it. Keep names, quotations, citation keys, and technical identifiers accurate. Use the author's stated preferences and the document itself to choose a language. Never infer the author's location or nationality.

## Start with the request

Identify the contribution and what the author wants back. A request to edit one sentence authorizes a local edit. Keep broader concerns in a separate note if they change the meaning of that sentence. For a review, report findings before making any changes the author has requested.

Treat the guidance below as editorial defaults. Follow the author's specific instructions and the venue's requirements. Flag conflicts that affect the deliverable. Apply only the relevant parts to other kinds of documents.

Read supporting material as needed. Resolve these paths relative to this file.

- [Draft a paper from evidence](references/draft-from-scratch.md) for a new manuscript or a full rewrite the author wants to tackle in stages. Resume from work already approved.
- [Writing examples](references/writing-examples.md) for sentence revisions, comparisons, and cases where a general rule needs judgment.
- [Submission checks](references/submission-checks.md) for equations, figures, references, and consistency checks. Limit a local review to the affected material.
- [Sources and editorial choices](references/source-and-logic.md) when asked where a recommendation came from or why it was adapted.
- [From a results table to an abstract](references/evidence-example.md) for a worked exercise. All the data in that exercise are fictional. Use the current project's evidence for actual papers.

## Find the contribution

Answer three questions. What did the authors do? What can readers now conclude? What understanding or decision could change as a result?

| Contribution | What the argument needs |
| --- | --- |
| Method | A concrete bottleneck, the change in design, its rationale, and a verifiable effect |
| Theory | The problem, closest prior results, assumptions, proposition, proof, and conditions of use |
| Empirical study | What was measured, the comparison, the observation, and the limits of inference |
| Dataset or benchmark | The capability being measured, gaps in existing coverage, construction and evaluation quality, and the research this makes possible |

Combine rows for mixed contributions. A theory paper can stand on a proof. An observation alone rarely identifies a mechanism. A method name, the number of experiments, or compliance with a protocol cannot establish the contribution on its own.

Find the best-supported insight and compare it with the closest prior work. If several accounts fit, choose the one that explains the main results, matters to readers, and can be stated precisely. Report whether prespecified criteria were met, including failures.

For a disputed claim, record the claim, the exact source location, what was measured or proved, counterevidence, and conditions. Separate observations, possible explanations, independent tests, and deductions. Track which data informed exploration, calibration, testing, or later analysis. Check averages against relevant subgroups. Keep theoretical assumptions, unfinished work, and gaps in the literature visible.

Call an expectation a field consensus only when the literature supports that description. State well-supported findings plainly. When evidence is thin, narrow the claim and identify the smallest missing piece that matters.

Work from the question, method, evidence, and limits the author can explain. If the material is sufficient, proceed. Ask only for information that would change the requested work. After polishing, compare the meaning with the original. Fluent prose can still be wrong.

## Guide readers into the technical argument and back

- **Opening.** Start with a problem that readers outside the immediate specialty can understand. Explain what makes it difficult, what the study asks, and why the answer matters. Introduce terms after explaining what the concepts do.
- **Technical sections.** Supply each prerequisite before relying on it. Define the objects and assumptions, explain the design or proof, and give enough detail to check and reproduce the work.
- **Ending.** Return to the opening question. State the finding, its limits, and its wider implications in ordinary language. Readers should be able to follow the answer without reconstructing an equation.

Use this progression flexibly. Check what readers know as they enter each section. Keep essential conditions near the claim they qualify, even when the appendix gives the full derivation. Avoid filling the introduction with implementation details or unexplained test names.

Define necessary abbreviations and symbols on first use. Include type, dimensions, indices, range, and units where helpful. Check the abstract and body separately when each must stand alone. Use consistent names and notation across prose, equations, figures, tables, and appendices.

## Write a self-contained abstract

Build the argument in this order. Adjacent steps can share a sentence.

1. **Problem.** Describe a specific research need or practical difficulty. Ground an application in real constraints. For theory or controlled studies, describe the object of study directly. Skip broad declarations and generic openings such as "We study" when they delay the question.
2. **Gap.** State the precise uncertainty or missing capability and why it matters. Represent prior work fairly.
3. **Approach and finding.** Explain the idea used to address the gap and give the evidence that carries the answer. For theory, name the result and its assumptions. Include only the comparisons and numbers readers need.
4. **Conclusion.** Say what the finding changes about the opening problem. Place a material failure or qualification beside the relevant finding.

Respect the word limit. Explain the purpose of a named method when introducing it. Leave the full implementation and evaluation protocol to the body.

## Connect the introduction, related work, and conclusion

Start the introduction with a recognizable problem. Explain what readers already know, what remains uncertain, the idea behind the study, and what the evidence adds. Frame contributions as knowledge or capabilities gained. Write each research question as a brief, self-contained question that names the objects and the relationship under study.

By default, put related work after the introduction. Group studies by question or approach. For each close comparison, explain the following.

- What problem did the authors address, and how?
- What did they establish, and under what conditions?
- Which part does the current paper build on or extend?

Place citations next to the claims they support. Match each method or dataset to its source. Check the closest original works before claiming a gap. One paper's omission cannot establish a field-wide gap. Never invent references or substitute a venue's reputation for checking the source.

For a substantive comparison, include a compact table with verifiable dimensions that fit the research question. Compare numbers only under compatible conditions. Distinguish information the source did not report, criteria that do not apply, and facts that remain unknown. Choose criteria for scientific relevance. Explain the differences in the prose.

Open the conclusion with a direct answer. Explain what readers learned, where it holds, and which wider implications follow. Translate technical conditions into intelligible concepts unless a mathematical summary is required. Keep exact derivations in the technical sections. Avoid introducing new results, unexplained acronyms, or a list of experiments.

## Organize experiments around questions

For each question, identify the relevant comparison, explain why it bears on the question, and interpret the result and its limits. Order experiments by the argument they support. Use only work that was actually done. For theory, follow the dependencies between assumptions, lemmas, and the main result.

Lead each results paragraph with the key observation. Retain contrary results and conditions that affect interpretation. Distinguish a demonstrated mechanism from an explanation with partial support or an untested hypothesis. If several causes fit, state what the measurements leave unresolved. Preserve genuine uncertainty.

Keep design, observation, and interpretation distinguishable. If earlier results shaped a design choice, explain their exploratory role and how the choice was evaluated later. Use previews and cross-references where they help readers.

## Edit for clarity and precision

- Expand dense strings of nouns into clauses that identify who did what, to which object, and under what comparison. Preserve established terms, formal names, and useful hyphens, as in "task-specific."
- Choose conjunctions by meaning. Use "while" for a genuine contrast or simultaneous events. For a sequence, separate sentences often read better. Avoid comma splices.
- Prefer direct verbs such as "use." Specify what a count includes, which baseline a gain refers to, and how an average was calculated. Replace vague qualifiers with supported conditions.
- Match tense to the subject. Completed measurements, current descriptions, general facts, and interpretations may call for different tenses. Fix shifts that have no reason.
- State the actual design, finding, or condition directly. Avoid defending the authors against an alternative they never evaluated. Retain real failures, mathematical negations, important differences, and necessary scope limits. Use an active subject such as "we" when it clarifies responsibility.
- Remove editing instructions, replies to reviewers, internal draft numbers, layout decisions, and author self-evaluation from the manuscript. When a design is removed, update its dependent claims and references. Keep data roles, assumptions, cost boundaries, and software, data, or model versions required for reproduction.
- Explain what a result means. Repeating a table or announcing how carefully the authors wrote the paper adds little.

## Design figures readers can interpret

Give each figure one clear question. Choose the first figure for its ability to explain the problem, central finding, important failure, or essential design idea.

Use a palette with sufficient contrast, plus line styles, markers, textures, or direct labels. Make key differences visible without color alone. Keep visual encodings consistent across figures. Check grayscale and common color vision differences at the final size when tools permit. Report what you actually checked.

Align borders, grids, line weights, labels, and type sizes across comparable plots. Match legend entries to the text and panel labels to the caption. Follow venue requirements and prioritize legibility.

Define axes, units, baselines, uncertainty intervals, and statistics. Label conceptual illustrations. Trace measured curves to results. Show variation and failures that would change the conclusion.

## Make tables easy to compare

Use short, defined labels, meaningful column groups, consistent precision, and aligned values. Move long method descriptions into prose. Keep metrics, units, baselines, uncertainty, conditions, and negative results visible at a readable size. Explain symbols and how to read the table in its caption or notes.

Compare like quantities under compatible conditions. Apply boldface, rankings, and shading consistently and explain their meaning. Avoid implying statistical significance without a test. Separate diagnostic quantities and reference values chosen with test labels from rankings of deployable methods. Keep names and values readable without color.

Refer to each table in the body or appendix. Choose a single-column or full-width layout that fits the venue and the content.

## Deliver the requested work

Return the requested diagnosis, outline, revision, or review. When an explanation is useful, lead with the central finding and why it matters. Report unverified sources, data, and assumptions. Avoid promises of acceptance or an automatic demand for new experiments.

Check the parts relevant to the task before handing them back.

- Can someone outside the specialty understand the question, finding, and significance from the title, abstract, introduction, and conclusion?
- Can a technical reader trace each claim to a derivation or measurement and find the prerequisites in time?
- Are terms, symbols, and abbreviations defined where needed and consistent across the paper?
- Does the abstract connect the problem, gap, evidence, and answer?
- Does the discussion of prior work explain the closest studies and compare them fairly?
- Does each experiment answer a question? Do the average and subgroup results support the same wording?
- Are the comparisons, transitions, and tenses intentional? Have internal notes been removed?
- Can readers distinguish the figure elements in grayscale and interpret the tables without guessing?
- Do the evidence, counterexamples, and conclusion support the expectations set at the start?

For file edits, build and inspect affected pages when the change warrants it. Keep experiments and publication outside the scope of an ordinary writing request.
