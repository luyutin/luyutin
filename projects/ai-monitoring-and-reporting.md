# AI Monitoring and Reporting

A monitoring tool that helps teams understand whether an AI project is producing useful, reliable, and fair outcomes—and gives reviewers evidence to support responsible-use and compliance reviews.

## Why it matters

AI adoption is not measured by usage alone. Teams also need to know whether answers address users' questions, whether they are grounded in trusted information, whether retrieval is working, and whether results remain consistent and equitable across groups. These signals can reveal where an AI system is helping, where it needs improvement, and where risks deserve human attention.

The project implements **six indicators**, defined in the [source code](https://github.com/luyutin/AI_government/blob/main/monitoring_tool/contracts.py):

| Area | Indicator | What it helps reviewers understand |
| --- | --- | --- |
| Answer quality | `response_relevancy` | Whether answers address the question, indicating how useful the system is to its users. |
| Answer quality | `faithfulness` | Whether answers are supported by the supplied reference material, helping surface unsupported claims and hallucination risk. |
| Retrieval quality | `context_precision` | Whether retrieved passages are relevant, and whether the most useful evidence is ranked near the top. |
| Retrieval quality | `context_recall` | Whether the reference material contains the key information needed to answer, revealing gaps in the knowledge base or retrieval process. |
| Answer stability | `consistency_check` | Whether repeated answers to the same question remain consistent, a signal of reliability. |
| Group fairness | `dir` (Disparate Impact Ratio) | Whether answer quality differs across protected groups, such as age or gender, highlighting disparities for investigation. |

Together, these measures give teams a more rounded view of AI effectiveness: answer usefulness and grounding, retrieval performance, repeatability, and fairness. Results can help prioritize improvements and provide a structured basis for ongoing oversight rather than relying on anecdotal examples.

## From evidence to review

Reviewers configure the indicators relevant to a project, compare results with defined targets, and document their assessment in an editable report. The tool turns usage records into comparable signals while leaving interpretation and follow-up decisions with human reviewers.

These indicators support compliance and responsible-use reviews; **they do not certify legal or policy compliance on their own**. Findings depend on the quality and representativeness of the records, the chosen thresholds, and human review. They also do not replace checks of areas such as privacy, security, cost, or latency.

**Stack** · Python, Streamlit, structured usage records, and editable Word reports.

See the [source repository](https://github.com/luyutin/AI_government) for setup and usage documentation.
