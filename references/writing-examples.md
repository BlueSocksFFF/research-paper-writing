# Writing examples and limits

Use these examples to guide editorial choices. Adopt a scientific statement only when the current manuscript and evidence support it.

## Unpack a dense label

| Wording | What to do |
| --- | --- |
| source-selected weight-transfer effects | Spell out which weights were chosen and where they were used. |
| the effects of applying weights chosen on earlier tasks to a new task | Use this when it accurately describes the relationship. |
| task-specific parameters | Keep a familiar technical term when it is already clear. |

Preserve formal names and useful hyphens. Focus on the effort it takes a reader to reconstruct the relationship.

## Choose a connector by meaning

A contrast can fit into one sentence.

> Average accuracy improves, while accuracy with one example per class decreases.

A sequence often reads better in two sentences.

> We estimate the parameters on the training data. We then evaluate the model on the test data.

Choose the punctuation and conjunction for the actual relationship. A mechanical replacement with "while" can turn a sequence into a contrast. A comma alone cannot join two independent clauses.

## Explain the design directly

An author might write the following.

> We evaluate a fixed rule. We make no claim that it is optimal for every task.

Readers learn more from the actual comparison.

> The rule uses parameters selected on earlier tasks. We compare its accuracy on new tasks with the accuracy of equal weighting.

When there is a failure, report it directly.

> The rule improves average accuracy across the evaluated tasks, while performance with one example per class decreases.

The last sentence preserves information that changes the interpretation. There is no need to invent an alternative objective to defend the authors.

Remove an internal note such as "We place this result in the last row to highlight our contribution." Give the row a clear label and add a note if readers need help interpreting it. Keep information about data independence, proof assumptions, or what a timing measurement covers.

## Move from intuition to technical detail and back

| Paper | Opening | Technical core | Ending |
| --- | --- | --- | --- |
| Method | A concrete bottleneck | Design and evaluation | The capability gained and the conditions it requires |
| Theory | An intuitive example | Definitions, assumptions, theorem, and proof | How the theorem changes our understanding |
| Empirical study | A judgment worth testing | Measurements, controls, and analysis | What the observations establish and where the inference stops |
| Dataset | A capability that is hard to study | Construction, annotation, and evaluation | The new questions researchers can investigate |

Let the argument determine the number of sections. Introduce prerequisites in time for each technical claim.

## Write a theoretical abstract

Explain why the problem matters, identify the conditions prior theory leaves open, give the analytical approach and proposition with its assumptions, and state what the result means for the original question.

A proof can supply the result without an experiment. For a dataset paper, explain the research value of its construction and validation as well as its size.

## Compare related work

Choose columns that help readers judge the work, such as the research question, key idea, required information, assumptions, and scope. Keep entries short and explain the closest papers in the text.

- **Unreported** means the original source gives no value or statement for the item.
- **Inapplicable** means the criterion does not apply to the work.
- **Unknown** means the available material is insufficient to decide.

None of these labels establishes that a method lacks a capability. Compare theorem assumptions, implementation requirements, and measured performance using the evidence appropriate to each.

## Keep figures and tables legible

For three curves, pair distinct colors with solid, dashed, and dotted lines and circle, square, and triangle markers. Check whether each curve remains recognizable in grayscale and under common color vision differences.

For a wide table, group metrics, shorten repeated labels, and move long method descriptions into prose. Keep units, baselines, and relevant uncertainty in headers or notes. Retain unfavorable conditions and use type readers can read at the final size.

## Define symbols and choose tenses deliberately

> For $n$ scalar observations $x_1, \ldots, x_n$, we compute the mean $m = \frac{1}{n} \sum_{i=1}^{n} x_i$.

Here $x_i$ denotes observation $i$. A definition can precede or follow the equation. Use the same name and symbol when a figure shows the same mean. A median needs its own label.

> We measured latency on a single device. Figure 2 shows the distribution of these measurements.

The measurement is complete. The figure still shows it. Both tenses have a purpose. Verify the device, values, and figure against the source material.

## Leave unresolved causes open

If the only evidence is a loss with fewer training examples, describe that observation directly.

> Performance decreases when fewer training examples are available. These results do not establish the cause of the decrease.

If the authors suspect overfitting, identify the basis for that hypothesis and what would distinguish it from competing explanations. Keep it a hypothesis until the evidence warrants a stronger claim.
