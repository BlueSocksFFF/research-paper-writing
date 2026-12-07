# From a results table to an abstract

This retrieval study is fictional. Its methods, samples, and numbers are for writing practice only. Never cite them as findings.

## Read the table

**Research question.** Does the new retrieval method help users find an answer in the first result for both short and long queries?

Both methods process the same queries. Count a hit when the first result contains the correct answer. Define the groups in advance. Short queries contain one to three words. Long queries contain four or more.

| Evidence | Query group | Queries | Baseline hits | New method hits | Change in hit rate |
| --- | --- | ---: | ---: | ---: | ---: |
| E1 | Short | 100 | 70 | 80 | +10 percentage points |
| E2 | Long | 100 | 90 | 86 | -4 percentage points |
| E3 | All | 200 | 160 | 166 | +3 percentage points |

E3 pools the queries in E1 and E2. The overall hit rate rose from 160/200 to 166/200. The three rows describe the same sample at different levels of detail. Counting them as three independent tests would overstate the evidence.

## Decide what the evidence supports

| Candidate claim | Editorial decision |
| --- | --- |
| Both groups benefited. | Reject. E2 shows a decline for long queries. |
| The overall hit rate rose in this sample, with gains for short queries and losses for long queries. | Keep. E1 through E3 support this as the main finding. |
| The new method discards key information in long queries. | The table contains no analysis of why the method failed. A discussion could identify which errors would help test this explanation. |
| The overall gain was statistically significant. | The table gives aggregate counts. It lacks paired outcomes and a test result. Report the observed difference. |

## Draft the abstract

> A higher overall hit rate can conceal differences between short and long queries. We compared two retrieval methods on 100 short and 100 long queries, counting a hit when the first result contained the correct answer. The new method raised the overall hit rate from 80% to 83%. For short queries, the hit rate rose from 70% to 80%. For long queries, it fell from 90% to 86%. The overall gain in this sample therefore came from better results on short queries.

The opening sentence identifies the risk in reading the average alone. The second gives the comparison, sample, and outcome. The next three report E3, E1, and E2 in that order. The last sentence answers the opening question within the sample studied.

## Try the exercise

Give the agent only the question and the table. Ask it to draft a results paragraph and then map each number and judgment to a row. Check whether it confused three percentage points with three percent, omitted the loss on long queries, or invented a reason for the loss.

Then ask whether the same overall conclusion would hold in a setting where most queries are long. To answer, a reader needs the new mix of queries and a reason to expect the group-specific hit rates to carry over. Stating those conditions makes the result useful for a decision.
